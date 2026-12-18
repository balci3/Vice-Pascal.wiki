### Making a console-class D3D12 title behave on a Pascal GPU: the grey haze, the flickering lights, and the bill for every draw

> A record of what we found, where we found it, how we proved it, and what we changed.
> Everything below is measured on a single machine: **GTX 1080 Ti (GP102, 11 GB GDDR5X)**, 32 GB RAM, 32 logical cores — no RT cores, no mesh shaders, no fast FP16.
> Sources: `play.log` frame lines (one per 5 s), GPU timestamp breakdowns (`LARP_CARD_TIMES`), hitch records (`LARP_HITCH_MS`), and the layer's own `regions` accounting.

---

## 0. The project in one paragraph

Vice-Pascal is a D3D12 compatibility layer (a community fork of *Victory / larp*) that runs a console-class Xbox Series title natively on Windows, from files the user supplies. The title was built for a GPU with ray-tracing units, mesh shaders and hardware fp16. Pascal has none of those. The layer translates, emulates, and re-budgets until the frame fits. This journal is about one day of that work: the day we killed a three-day-old lighting bug, and the day we realised how much the rest of it costs.

---

## 1. The instrument

Before any of the fixes below could exist, the layer had to be able to say *why* a frame is slow or wrong. Everything in this journal starts from the same three lines of output.

### 1.1 The frame line (every 5 s)

```
6.7 fps, 148.9 ms/frame (4.2 ms preparing: copies 0.0 ms 0.3 MB; 20.7 ms on the GPU; 0.0 ms copying back 0.0 MB), 6699 draws/frame;
dropped per frame: 0 without a host pipeline (0 being made), 0 indirect executions
```

* `preparing` is CPU time to translate the title's commands for the GPU.
* `on the GPU` is the time the submitting thread actually waits for a submitted batch to finish.
* `draws/frame` is the single strongest predictor of frame time.

A second line covers the presents themselves:

```
times between presents over 126 frames: shortest 17.7 ms, median 33.4, 95th percentile 41.1, 99th 182.8, longest 533.4
```

### 1.2 The hitch line

When `LARP_HITCH_MS` is set, any gap between presents above the threshold is logged with a full decomposition:

```
hitch: 151.3 ms between presents: preparing 6.1 ms (tex_send 0.9, title memory copies 0.0),
execute 2.0, present 0.2, waiting for the card 0.0, copying back 0.0, other 143.0;
vram=5750/10339MB shared=1094MB; dstorage(jobs=155 work=26.8ms ... wait_max=1.9ms depth=0 refused=0);
6612 draws, 10 submissions, 0 pipelines made on a waiting title thread, 0 made in all, 0 being made now
```

The buckets matter. **`other` is everything the layer did *not* do**: the title's own thread time, its waits, its work between presents. A high `other` means the layer's GPU path is not the bottleneck — a fact that reshaped three separate investigations below.

* `LARP_HITCH_MS=150` (the shipping value) is quiet and misses 90–120 ms spikes.
* `LARP_HITCH_MS=80` is the sweet spot for diagnosis (~14 lines/min).
* `LARP_HITCH_MS=60` is useless noise: 4,096 of its 5,279 records were just ordinary 17–22 fps frames, whose natural frame time is 55–65 ms.

### 1.3 `LARP_CARD_TIMES=1` — the GPU's own clock, by pipeline

The layer can put a GPU timestamp at every pipeline change and report the card's time **by what ran**:

```
the card's time by what ran (LARP_CARD_TIMES), per frame over 49 frames:
graphics queue 106.62 ms in 1777 kinds ... the heaviest as ms a frame:
mesh b7a81f5b96f4ca93 3.843 (197.6 stretches a frame, longest stretch 0.232ms); ...
```

Two warnings, both learned the hard way:

1. **The instrument costs.** With the per-pipeline marks on, the same scene ran at **8–15 fps instead of 20–24** (menu, where almost nothing is drawn, stayed at 30 fps / 0.47 ms — proof the overhead scales with work, not with the clock). `LARP_CARD_TIMES` is a magnifying glass you cannot play with.
2. **It is still gold.** See §6: it showed that the GPU's time is overwhelmingly in the *emulated mesh programs*, not in rasterisation.

### 1.4 The screenshot truth machine

A small MCP server (vision model `qwen4-35b-a3b`, fallbacks `qwen3.8-flash`, `qwen3.7-plus`) reads screenshots and returns both a description and a numeric `image_stats` report: mean luma, p05/p50/p95, percent dark (<16), percent black (<8), percent bright (>200). Every light claim in this journal is backed by those numbers, not by vibes.

---

## 2. Case study 1 — The grey haze: a gamma trap hiding in the post-processing shader

### 2.1 The symptom

For three days the night scenes had a grey, slightly magenta haze that **came and went**: a "filter" that appeared to slide over the screen, worst at night, worst indoors, worst when the camera moved. Indoors the same scenes were sometimes pitch black.

### 2.2 Hypothesis A — the no-RT GI fallback (wrong ladder, right direction)

The first suspect was the "no ray tracing" lighting fallback. The title's console shaders gather indirect illumination from an irradiance cache; the Xbox has RT/GPU-driven paths that Pascal does not. Six gather shader families (36 sites) carry a hard-coded **miss ambient** of `0.35f` — as raw bits `1051931443u`:

* `b58eb3ca6ee46427` = `IrradianceCache_GatherVBuffer_WithFar` (the one the title actually dispatches)
* `3592426e3e9142d8` = `Primary_GatherVBuffer_WithFar`
* … and four more families

Inside `b58` the ambient value is written to `rwbuf_5_320` in **R5G5B5** form: `max(0.032258, x)` then `uint(31x)` — a quantisation step of `1/31 ≈ 0.0323`. The VBuffer `rwbuf_5_224` is an f16 buffer with a `-1` sentinel (`0xBC00 = 48128u`) that overrides the record — untouched.

**Diagnostic A/B:** raise the b58 miss ambient from `0.35f` to `0.95f` for one session (a 6-line edit, shipped as DXIL through the hash-replace path).

Result: `p05` luma rose from ~30s to **54**, `dark < 16` went to 0 %. The interiors lit up — and the haze got worse. Lowering to 0.55 changed almost nothing (`p05 50–52`); doing the same to `3592` changed nothing either. Conclusion: the interior floor was **not** the gather ambient. The walk up the shader stack had found the right direction but the wrong floor.

### 2.3 Hypothesis B — the post-process "shadow lift" block

The layer's own post-processing shader (`crates/larp-gpu/src/planes.rs`) contains a block guarded by `if (shadow_lift > 0.0)` (default `LARP_SHADOW_LIFT=0.35`):

```
dark_w  = pow(saturate(1 - lum * 8.0), 3.5)          // deep-shadow weight, knee 8, pow 3.5
hole_w  = pow(1 - saturate(lum * 28.0), 3.0)         // black-hole weight
frame_max = max of pixel luma and 5 fixed taps: (0.15,0.5) (0.85,0.5) (0.30,0.85) (0.70,0.85)
scene_on = smoothstep(0.0, 0.0004, frame_max)        // "is there a scene at all?"
center_w = exp(-|c|² / (2·0.30²))                    // screen-centre weight
night    = 1 - saturate(frame_max / 0.15)            // 1 at night, 0 in daylight
lift_eff = shadow_lift * (0.3 + 0.7 * night)
n = n * (1 + lift_eff * 4.5 * dark_w)
  + float3(0.050, 0.052, 0.060) * lift_eff * dark_w  * scene_on
  + float3(0.085, 0.088, 0.100) * lift_eff * hole_w  * scene_on * (0.5 + 0.5 * center_w)
```

Then the result goes through an S-curve and a saturation stage.

**The "gamma trap":** the two additive vectors are **linear-light constants**, but they land in PQ/linear space and get encoded to sRGB at the end.

* `0.050 × 0.35 = 0.0175` linear → `0.0175^(1/2.2) ≈ 0.158` → **40/255** on a pure black pixel.
* Adding the hole term (~0.032 linear total) → sRGB **≈ 54** — exactly the grey floor everyone was staring at.
* The vectors are blue-heavy (`0.085, 0.088, 0.100`) → **magenta/blue cast**.
* `night = 1 − frame_max/0.15` is a hard switch sitting at a threshold the `frame_max` estimate crosses as the camera moves → `lift_eff` flips between `0.105` and `0.35` → the floor breathes between ~33 and ~58, and the multiplicative term between 1.47× and 2.58× → **the "filter coming and going"**.

So the haze was the shadow-lift block's own additive floor, in a region (`shadow_lift > 0`) that was supposed to *lift* dark scenes.

### 2.4 The two tests that settled it

| Test | Change | Result |
|---|---|---|
| **B** | Keep `LARP_SHADOW_LIFT=0.35`; shrink the additive vectors to ~1/10 (`0.005…` / `0.0085…`) | Grey flashback still returned (`p05=19, p50=24, p95=32` flat band), interior lights blinding (`bright>200` 13.3 %), then a crash → **rejected** |
| **C** | `LARP_SHADOW_LIFT=0` (**block skipped entirely**) + b58 ambient `0.95f` | `p05 0–3` (true blacks preserved), `p50 11–66`, `p95 82–188`, `dark<16` 32–60 %, `bright>200` 0–3.5 % → **structural lift, no haze** |

C won. Vision agreed: "most frames good, natural colour". The night interiors stopped being black *by rising out of real geometry and light*, not by an additive floor. `b58` keeps the 0.95f override; `3592` stays at 0.35; `LARP_SHADOW_LIFT=0` is now the shipping preset ("nolift").

**Lesson:** an additive bias in linear light is not a subtle tweak. In sRGB it is a floor 30–40 levels above zero, and if it is keyed on a frame-level statistic, it becomes a visible flicker. Measure the floor, don't argue about it.

---

## 3. Case study 2 — The flickering lights: a stale host copy inside an alias pool

### 3.1 The symptom

Night interiors: lights and shadows "come and go" — a lamp is on, then off, then on, for no reason. Screenshots taken in the same room within seconds:
`14:43:15 → mean luma 18` · `14:43:20 → 14.2` · `14:43:31 → 34` · `14:44:08 → 57`.

### 3.2 The find

In the same seconds the log carries this error — five times between 14:43 and 14:52:

```
ERROR larp_gpu::regions: title memory read inside a buffer the GPU owns:
  the bytes there are not what the GPU holds ... reader=crates\larp-gpu\src\shadow.rs:2993:9
  at=0x... len=252292..1121644 ... buffers=0x...+... taken in frame ...
```

The times line up to the second: **14:43:29 → ERROR, screenshot 14:43:31; 14:44:09 → ERROR, screenshot 14:44:08.**

`shadow.rs:2993` is `Shadow::copy`, the layer's **host mirror of title memory** ("shadow copy"). At submission time, `take_exact` refreshes the host copy for every range the title's buffers are read through views. The `regions` accounting checks each such range against the layer's **alias pool** (`owned()` — the "takma ad havuzu" / alias pool in the overlay): windows of title memory that are placed partly over a buffer the GPU itself owns. When a host copy reads such a range, it copies *title bytes* — but the GPU sees whatever the pool buffer holds. Host and card disagree.

The lights' visibility/shadow data lives in title memory read this way, so the disagreement shows up as lights and shadows flipping frame to frame.

Why this was relatively easy to catch: `regions` had been reporting the lighter condition (`a window of title memory outside buffers is made partly over a buffer the GPU owns`, WARN, 17–19 per session, considered background) for days. The ERROR-level "**title memory read inside**" was new to this scene, and its timestamps matched the screenshots.

### 3.3 Status and fix direction

The defect is a coherence gap between the shadow host copy (`shadow.rs` `take_exact`/`copy`) and the alias pool (`regions.rs` `owned`). Two candidate fixes are written up for the next patch:

* when a refresh range intersects a GPU-owned buffer, build the host copy from the GPU bytes instead of the title's; or
* exclude/offset such ranges in the alias-pool placement so the two never overlap.

Until then the symptom is intermittent, tied to specific rooms, and logged under `larp_gpu::regions`. (Note: the diagnostics `regions::read` call sits behind `cfg(feature = "diagnostics")`; release builds do not emit this ERROR, so the diagnostics build is the one that sees it.)

---

## 4. Case study 3 — The bill for every draw (where the GPU time actually is)

### 4.1 The shape of the performance

With the final preset the game is **GPU-bound and nothing else**:

* CPU `preparing` median **3.9 ms** (max ~12 ms) per frame.
* `waiting for the card` is ~0 most of the time; the GPU queue is saturated.
* Frame time scales almost linearly with `draws/frame`:

| draws / frame | median FPS (final preset) |
|---|---|
| < 2 000 | 28.9 |
| 2 000 – 4 000 | 26.9 |
| 4 000 – 6 000 | 21.7 |
| 6 000 – 8 000 | 19.8 |
| 8 000 – 10 000 | 17.7 |
| 10 000+ | 15.7 |

A simple model fits the night: **T ≈ 15.6 ms + ~7.6 µs × draw**, capped at 30 fps by the title's own frame-rate setting (and `LARP_FRAME_RATE=30`).

### 4.2 What `LARP_CARD_TIMES` showed

One instrumented session (8–15 fps, instrumented) gave the top-40 GPU-time breakdown at 14:10:02 UTC:

| category | items in top-40 | sum |
|---|---|---|
| **mesh programs** (emulated console mesh shaders) | **26** | **28.9 ms** |
| compute (emulation work) | 4 | 4.1 ms |
| `draws: vertex + pixel` (real rasterisation) | 3 | 2.0 ms (heaviest pixel program 0.79 ms) |
| between lists / gaps (incl. 1.35 ms timestamp read-back) | 6 | 7.1 ms |
| other | 1 | 3.8 ms |

The single heaviest item was a mesh program (`mesh b7a81f5b96f4ca93`, 3.84 ms/frame, dispatched **197.6 times per frame**. Many other mesh programs run 30–110 times per frame. The 49-frame window saw **1,777 distinct program signatures**.

Read with the caveat that the instrument itself inflates the count of "kinds", the message is clear: **the GPU's time goes into the emulated mesh-shader programs**, not into rasterisation and not into the layer's own compute.

### 4.3 What did not work (and why)

`LARP_MESH_EMU_COMPACT=1` (compaction of emulated mesh draws) was carried over from an earlier +14 % measurement — and did nothing. The log said why in one line:

```
mesh-emul compaction summary (first 2048 draws): compacted=0 fallback=2048
  (legacy_indexed=2048, capacity=0, pipeline=0)
```

Every draw was `legacy_indexed`: with `LARP_MESH_SEMANTIC=0` the pipelines have no semantic group layout (`group_bytes == 0`), and the compaction pass has nothing to compact. Enabling it is a separate, riskier experiment (it changes the mesh-shader translation), not a free switch.

### 4.4 Frame generation: a feature that breaks the game

The layer can generate frames with FSR (2×). A 23-minute session with it on (15:30:43 → 15:53:25) was followed by a simple report: **"AMD FSR açınca oyun mekanikleri bozuluyor, bazen ilerlemiyor"** — with frame generation on, game mechanics misbehave and progress can stall.

Mechanism (plausible): inserted frames alter the presentation cadence the title expects; anything keyed on presents (pacing, input timing, some scripted mechanics) slips. It also lines up with the earlier post-pad-reconnect failure: the title re-created its FSR upscaler context **twice in two seconds** (`12:27:39.15`, `12:27:40.90`), the next frame took **2.44 s**, and the game then sat at **3.4–3.6 fps** for 30 seconds (all time in `other`, `waiting for the card` 0).

Decision: **frame generation is locked off** in the presets (`LARP_FRAME_GENERATION=0`; the env var overrides both the in-game menu and `settings.ini`).

---

## 5. Case study 4 — The texture starvation: `stream_budget = 2400`

The user report: "when I drive fast, textures don't load."

The log knew:

```
pager: streamed memory: the title's pool budget lowered from 3977 MB to 2400 MB (--stream-budget),
  its category budgets from 1029.0, 96.0, 100.0, 80.0, 100.0 ...
```

And the comment in `options.ini` says the same thing in advance:

> *"The game's budget for streamed textures and geometry in MB: default, or a number lower than the game's own (6236 as a Series X, 3977 as a Series S) … **The game drops texture detail to fit; too low and textures load and drop in turn.**"*

`2400` is 60 % of Series S's own 3977 — so the streamer was being forced to evict exactly what it had just loaded. Loading bursts showed DirectStorage depth up to **1,185 jobs**, `wait_max` 351 ms and 2,853 jobs in one burst.

Change: `stream_budget` → **3000** (single variable). Result in the next 41-minute session: median FPS 21.1 vs 19.8 (VRAM peak ~7.8 / 10.3 GB budget — healthy), and the 2–4k draw band went **23.3 → 26.9 fps** and 4–6k **20.0 → 21.7 fps** — the streaming stalls that sat inside those frames were part of the frame time.

---

## 6. Case study 5 — The GPU hangs (`0x887A0006`) and the price of DRED

### 6.1 The crashes

Five times in a single day the device was removed with `0x887A0006` (device hung), on five different presets (including the cleanest one):

| time (UTC) | session | last line before removal | `between submissions … for` | flights | lists |
|---|---|---|---|---|---|
| 13:50:06 | long | `after 14 submissions sent ahead of 334 lists` | 5 205.6 ms | 14 | 334 |
| 16:09:10 | 43 min | `after 15 submissions sent ahead of 338 lists` | 4 571.0 ms | 15 | 338 |
| 16:42:57 | 9 min | `after 15 submissions sent ahead of 321 lists` | 4 241.4 ms | 15 | 321 |
| 19:13:01 | 49 min | `after 14 submissions sent ahead of 321 lists` | 4 307.3 ms | 14 | 321 |
| 19:57:25 | 41 min | `after 8 submissions sent ahead of 147 lists` | 18.5 ms | 8 | 147 |

Every one says the same sentence: **`no breadcrumbs: device-removed data is off (LARP_D3D12_DRED=1 records the command each list stopped at and the faulting address)`**. The last case is different in one detail: the submitting thread noticed the removal after only **18.5 ms** instead of ~4.5 s — a faster signal, same error code.

The landing lists are full of dozens of compute, mesh and draw pipelines — no single recurring culprit (`53bf43a0abccda0e` appears in three of them, but among thousands of pipeline-switch entries; 776 distinct compute hashes in one landing set). Without breadcrumbs we cannot say which command hung.

### 6.2 DRED is not free — measured

Turning DRED on (`LARP_D3D12_DRED=1`: auto-breadcrumbs + page faults forced on, plus a `SetMarker` on every one of the title's draws and dispatches) dropped the same scene from **23–25 fps / 41.2 ms to 6.3–6.9 fps / 146–158 ms** — a **~3×** cost. The frame decomposition was telling: `preparing` 4–10 ms, `execute` 2 ms, `waiting for the card` 0, **`other` ≈ 145 ms**.

### 6.3 The split

DRED's two halves are separate settings, and the layer's per-draw markers are a third cost of its own. We split them:

| `LARP_D3D12_DRED` | runtime auto-breadcrumbs | runtime page faults | layer `SetMarker` per draw |
|---|---|---|---|
| unset / `0` / `off` / `no` / `false` | — | — | — |
| `breadcrumbs` / `bc` | on | — | on |
| `pagefault` / `pf` / `page` | — | on | **off** |
| `1` / `both` / anything else | on | on | on (old behaviour) |

The patch (one file, `crates/larp-gpu/src/host.rs`): `dred_modes()` parses the value once; `dred_on()` is "either half", `dred_breadcrumbs()` and `dred_pagefault()` gate the two `.Set…Enablement` calls independently; `HostList::note` / `note_program` now hang off `dred_breadcrumbs()`; `removal_data` says *"no breadcrumbs: page-fault mode (LARP_D3D12_DRED=pagefault); faulting address and allocations above"* instead of pretending the data is off.

Built (`cargo build --release -p larp`, 47 s) and deployed (`larp-opt.exe` SHA-256 `6EAC6A51…`, previous `57D0F5C9…` kept as `.bak-57d0f5c9`). Next: measure whether page-fault-only is cheap enough for a crash hunt (target: the 20+ fps regime); if it is, the next hang arrives with an address.

---

## 7. Case study 6 — Small things that added up

* **Frame-time jitter.** `times between presents` shows p99 of 90–103 ms and maxima of 96–122 ms in every session. With `LARP_HITCH_MS=150` nothing logged, which is why "it stutters" was dismissed for so long. At 80 ms: 62 gameplay hitches in 4.5 minutes — **42 of them `other`-dominated** (title thread; `preparing` median 8 ms, `other` median 78 ms) and **20 GPU-wait** (median 42 ms, in ~15.7k-draw heavy scenes). The jitter is the title's own tail plus GPU saturation at the top of the draw range — not one fixable switch.
* **RAM.** Process RAM: 3.8 GB at boot → 10.6–11.0 GB plateau (within ~7 minutes) → 7.1 GB after a scene change. No monotonic leak. The overlay's "RAM 20.6 GB" was system-wide memory (game ~10.9 GB + browser/chat/node ~10 GB); the overlay row itself was reading `private_bytes()` (commit) where the code comment said `private_resident()` (physical private working set) — a one-line wording bug, still to fix.
* **The disk.** In 8 days `cache\shaders` had grown to **456,771 files / 20.5 GB** and `cache\pipelines` to **205,700 files / 3.65 GB** — no pruning. Deleting them freed 27.5 GB (plus temp/crash dumps → 45 GB total; drive free 27.8 → 73.0 GB). The cache needs an age/size cap.
* **VRAM/RAM goals.** VRAM hovers at 7.6–7.9 GB of a 10.3 GB budget; shared memory ~1.1 GB; process RAM plateaus at 10–11 GB. Lowering `stream_budget` to save memory is the wrong lever — it starves textures (§5).

---

## 8. The numbers (final preset, 18 Dec 2026)

Output 1664×936 · FSR 3.1.6 Quality 0.667 (internal 1104×624) · 30 fps cap · frame generation OFF · `LARP_SHADOW_LIFT=0` · b58 ambient 0.95f · stream budget 3000 MB.

| Session (UTC) | Duration | Gameplay samples | Median FPS | Mean | p95 | Min–Max | Median frame |
|---|---|---|---|---|---|---|---|
| 15:26–16:09 | 43 min | 407 | 21.7 | 22.2 | 30.0 | 12.5–30.1 | 46.1 ms |
| 16:33–16:42 | 9 min | 79 | 21.9 | 22.9 | 30.0 | 14.4–30.2 | 45.7 ms |
| 18:24–19:13 | 49 min | 475 | 19.8 | 20.6 | 30.0 | 13.2–30.2 | 50.5 ms |
| 19:16–19:57 | 41 min | 385 | **21.1** | **22.0** | 30.0 | 14.5–30.8 | **47.5 ms** |

Combined 18:24 + 19:16 sessions (860 samples, same final config): **median 20.4 fps, mean 21.2 fps, p05 15.6, p95 30.0 (cap), median frame 49.1 ms**. CPU `preparing` median 3.9 ms. VRAM peak 7.8 GB / 10.3 GB budget. In-game hitches ≥ 150 ms: 154–211 ms, plus the world-load outliers (~1.6 s).

---

## 9. What we got wrong (kept honest)

* **Ambient 0.35 is not the haze.** It was the right family and the wrong store. The floor lived in `planes.rs`, a post-process block we had written ourselves.
* **COMPACT is not free performance.** It cannot fire without the semantic mesh scheme; measured `compacted=0`.
* **`LARP_CARD_TIMES` is not a normal-play tool.** It halves the frame rate.
* **Smaller is not always cheaper.** `stream_budget=2400` saved nothing visible and cost texture load latency.
* **DRED is not a debug switch you can leave on.** ~3× cost on Pascal; and even its parts need measuring.
* **"FPS dropped" was not always FPS.** DRED turned 24 fps into 6; frame generation turned mechanics into mush; a pad reconnect turned a title into 3.6 fps for 30 s. Read the log before the FPS counter.

---

## 10. Open problems / next steps

1. **GPU device removed (0x887A0006)** — five in one day; needs the `LARP_D3D12_DRED=pagefault` measurement, then a crash hunt with page-fault addresses (if the mode is cheap).
2. **Light/shadow flicker** — the alias-pool vs shadow host-copy coherence; fix drafted around `shadow.rs take_exact` / `regions::owned`.
3. **Mesh-shader emulation cost** — the card spends most of its time in emulated mesh programs (single programs dispatched ~200×/frame). Targets: batching, translation-level work, the loop-guard tax in translated shaders (`LOOP_LIMIT` iteration counters on every un-counted loop), and `LARP_SHADER_OPT` pass audits.
4. **Small overlay / reporting fixes** — game name instead of the hard-coded signature, RAM row `private_resident()`, labelled VRAM triple.
5. **Cache hygiene** — age/size cap for the shader and pipeline caches.

---

## Appendix — useful switches from this day

| Switch | Meaning |
|---|---|
| `LARP_HITCH_MS=80` | log every ≥80 ms gap with its full bucket breakdown |
| `LARP_CARD_TIMES=1` | per-frame GPU time by pipeline (costs ~3× fps) |
| `LARP_SHADOW_LIFT=0` | skip the post-process shadow-lift block entirely (final preset) |
| `LARP_FRAME_GENERATION=0` | lock FSR frame generation off (also overrides the menu/settings) |
| `LARP_D3D12_DRED=pagefault\|breadcrumbs\|1` | DRED parts (split): page faults alone, breadcrumbs+markers alone, or both |
| `stream_budget` (`options.ini`) | streamed texture/geometry budget in MB; below the title's own (3977 for Series S) textures load and drop in turn |
| `LARP_LOG=info` | frame lines, hitch records, memory lines, warnings |
