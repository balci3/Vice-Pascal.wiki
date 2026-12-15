# Vice-Pascal Engineering Wiki — Running Console-Class D3D12 on NVIDIA Pascal (GTX 1080 Ti)

> **Mission:** Documenting the real hardware limits, false leads, empirical measurements, and breakthroughs discovered while optimizing a D3D12 compatibility layer for a 2017 Pascal GPU (**GTX 1080 Ti / GP102**, 11 GB GDDR5X) running a next-gen console title built for hardware Mesh Shaders, Ray Tracing, and hardware decompression.

---

## 1. Why a 11.3 TFLOPS GPU Struggles With Next-Gen Console Titles

On paper, the GTX 1080 Ti has ample raw compute (3,584 CUDA cores, 484 GB/s bandwidth). In practice, modern Xbox Series X|S titles depend on three hardware blocks that Pascal lacks:

1. **No Hardware Mesh Shaders (`DispatchMesh`):** Every mesh draw must be emulated as a **Compute pass** (writing vertices into a double-banked VRAM ring buffer) → **UAV-to-SRV/IndirectArg barriers** → **Graphics `ExecuteIndirect` replay**.
2. **No Hardware Ray Tracing (`DXR 1.1` / `RTGI`):** Causes dark interiors, distant shoreline reflection fallbacks, and screen-space shadow disocclusion trails.
3. **No Hardware Asset Decompression (`zlib/DEFLATE + BCPack`):** Must be emulated on host CPU threads via DirectStorage workers.

**Key Lesson #1:** Lowering render resolution (`1280×720` vs `1664×936` at FSR Quality) barely changes FPS. On Pascal, **synchronization (flushes, ring wraps, barriers) — not pixel fillrate — sets the steady-state frame rate.**

---

## 2. The Three-Regime Performance Model

Every frame time on Pascal is governed by three distinct regimes:

- **Regime 1 — Steady-State Emulation Overhead:** Emulated mesh draws trigger ring wraps (`~58/frame`) and barriers (`~671/frame`). In dense scenes, this bounds native outdoor FPS to `20–30 FPS`.
- **Regime 2 — The VRAM Corridor:** Bounded below by the game's streaming working set (`stream_budget` too low = missing buildings/water) and above by the Windows DXGI VRAM budget (ring + streaming too high = WDDM paging freezes of `1.5–2.3 s`).
- **Regime 3 — Impulse Hitches (`400–1,383 ms`):** Sudden freezes during region transitions, completely separate from steady-state FPS.

---

## 3. Mistakes & Falsified Hypotheses (What Did *Not* Work)

Sharing what failed is just as valuable as sharing what worked:

| Experiment / Idea | What Happened | Lesson Learned |
|---|---|---|
| **Throttling Texture/Mip Drains** (`MAX_UPLOADS=24`, `MAX_MS=4`, `MAX_OPS=24`) | Shared RAM bloated from `1.2 GB` → `5.3 GB`, road textures turned black on load, and `other` stalls jumped to `1.7–3.1 s`. | Never create backpressure on upload queues; game threads stall waiting for staging space. |
| **Lowering `stream_budget` to `1800 MB`** | Active buildings disappeared and water turned flat grey, even with `5 GB` of free VRAM. | Confusing process RAM with DXGI VRAM leads to false cuts. Keep `stream_budget = 2400`. |
| **Ring ≥ `1024 MB` + `stream_budget = 2600`** | Hit DXGI VRAM ceiling → `1.5–2.3 s` WDDM paging freezes. | `768 MB` (`85/15` vertex/index split — mathematically optimal for our `8:1` wrap ratio) is the sweet spot. |
| **`LARP_SKIP_SHADOW_MESH=1` (Skip all shadow meshes)** | Near-camera hair and beards glowed bright orange. | Use `smart3`: keep Cascades `0–1` & indoor `256×256` local lights intact; filter only Cascade `2` small clutter (`<=16` groups) and skip Cascade `3`. |
| **`LARP_MESH_EMUL_INDIRECT_GROUPS=256`** | Black square holes in water and docks (large indirect draws clipped). | Keep main scene at `512`; only tighten shadow cascades (`128` near, `64` far). |
| **`LARP_HALF_SHADOW=1`** | Sawtooth `21 ms / 68 ms` frame pacing. | Never alternate shadow cadence on Pascal. |
| **`LARP_UPSCALER=off`** | Instant FSR4 assertion crash. | Always keep `LARP_UPSCALER=fsr` (`scale=0.667` for Quality or `1.0` for Native). |

---

## 4. The Breakthrough: Solving the 1.1-Second Freezes (0 Hitches!)

For days, our logs showed mysterious `1,000–1,345 ms` freezes where GPU `execute` was `0.9 ms`, `present` was `0.3 ms`, and `pipelines made` was `0`.

1. **Step 1 — Direct `dstorage` Instrumentation:** Adding per-hitch `dstorage(jobs, work, wait_max)` counters revealed a **0.905 Spearman correlation** between `wait_max` and frame time (`24/24` freezes ≥ 500 ms had `wait_max ≥ 80%`).
2. **Step 2 — Phase Splitting (`read` / `decode` / `write`):** Splitting `dstorage` into its phases revealed a shock: on a `1,191 ms` freeze with `11,044 ms` total worker time, **`read + decode + write` was only `38.4 ms`!** Over **99.6%** of the stall was happening *outside* disk I/O and decompression.
3. **Step 3 — Finding the 3.07 GB Thundering Herd:** In `crates/larp-gpu/src/texevents.rs` (`upload_then`), whenever the `192 MB` upload arena filled up, **all 16 `dstorage` workers released `QUEUE` simultaneously and called `CreateCommittedResource(192 MB)` at the exact same millisecond** — allocating **`16 × 192 MB = 3.07 GB`** of pinned WDDM memory at once, then throwing 15 of them (`2.88 GB`) away!
4. **The Fix:**
   - Added a double-checked `ARENA_MAKE` lock so only **1 worker** allocates a new `64 MB` arena (`LARP_TEXTURE_UPLOAD_MB=64`) while the other 15 cut from it immediately.
   - Isolated `dstorage` workers onto background CPU cores (`16–31`) away from title threads (`0–15`) via `LARP_DSTORAGE_PIN_BG=1`, and expanded staging to `128 MB` (`LARP_DSTORAGE_STAGING_MB=128`).

### Measured Before vs. After (GTX 1080 Ti)
- **Before:** 75 hitches in 33 min, 24 freezes of `500–1,917 ms`, `dstorage wait_max = 1,173 ms`.
- **After:** **`0` hitches ≥ 150 ms** across `2m 43s` (`20.4 million` mesh draws), `landed = 4.1 ms`, `wait_max = 22.6 ms`, `refused = 0`.

---

## 5. Known Pascal Non-RT Visual Quirks
- **Dark Interiors:** Compensated via `LARP_SHADOW_LIFT=0.35`, `LARP_EXPOSURE=0.25`, `LARP_EXPOSURE_SOFT=1`.
- **Distant Water Edge Violet/Blue Line:** Harmless RT reflection fallback when hardware DXR is absent.
- **3D Phone Screen Scrolling Ghosting:** Normal FSR/TAA temporal blending on zero-motion-vector 3D surfaces.
- **Alt+Tab `0x887A0006` (Device Hung):** Disable Discord Hardware Acceleration & Game Overlay, and run in `borderless` mode.