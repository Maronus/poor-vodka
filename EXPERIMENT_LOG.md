# EXPERIMENT LOG (condensed; full measured table in FORK-4GB.md)

Rule (§9): hypothesis → implement → measure vs baseline → keep/revert.
Max two attempts per hypothesis without new evidence.

## Adopted (kept)
- Manifest identity excludes exe hash (+legacy fallbacks): kills 83k-pipeline
  recompile storms on rebuild. Tests in `pipeline/manifest.rs`.
- Demand-burst pipeline workers: cold-run stalls 1663/max2.4s → ≤42/max524ms.
- Dyn governor (draw-scale, then density to 0.10): walking 4.4→16–17 fps;
  city density engagement/recovery observed in user drives.
- Stream floor 1800 MiB ≤6 GiB cards (fork); launcher `--stream-budget 2000`.
- Thin threads 8→6→**4**: prep replicated lower twice (3.8 vs 6.8 ms @3–6k
  draws; 8.7–10.0 vs 14.1 @9k+), thin_wait 0.0. (round 2)
- DLSS **preset L**: pooled multi-window captures (44 pairs/arm):
  MAD 1.61 vs K 3.04; changed-px 2.0% vs 7.2%; GPU neutral. (round 2)
- Sharpening **0.1 kept**: full-res pair shows 0.2 MAD +74% (2.97 vs 1.71).

## Rejected (measured, do not retry without new evidence)
- HOST_FLOAT (identity storm), HEAP_DIRECT (prep win didn't replicate),
  Ultra Performance/Ultra Quality upscaling, MVFG/DLSS-G (GPU ~180 ms),
  FSR FG (GPU +15 ms), FG-off (native unchanged, displayed halves),
  stream-budget 1400 (refusals ↑), swap buffers 3/4 (no dose-response;
  Present block is generation-bound), async presenter (XeSS fails
  off-thread), title priority cap (neutral-worse), DEFER_LISTS=auto
  (adapt keeps title threads 12/12 yet prep +50% — blind to prep),
  Balanced as default (13.3 @6.6k draws = Quality; image cost only),
  DRS default-on (stepped to 0.333 in city; user: horrible image),
  card-budget/shared-owned as defaults (work mechanically; no clear gain;
  user city verdicts stand), stream-budget 2600 (inconclusive-neutral).
- DLSS-G via Streamline (controlled retest, static scene, card-budget 2600): Streamline engages (it was never broken — XeSS selection skips init by policy, host.rs:1856). `present_ms` collapses 40→0.9 ms but prep 11.1 ms, thin_wait 7.7 ms, GPU 31.9 ms, Streamline allocates 4018 MB over its WDDM budget. Net worse than XeSS. REJECTED (again); proves frame is pipeline-depth-bound — waits relocate, only work cuts count.
- MFG-Unlocker-off XeSS arm: zero mentions/failures change; present_ms unchanged. Unlocker taxes nothing measurable; profile unchanged.
- Pressure-exceed gate (wave1 spike): never triggered in walking (level capped 2, refused=0) — needs city refusal pressure; default-off, unit-tested, pending user city test.
- Async presenter, lock-fixed (spike/wave1-quickwins 73a347d): generation failures 20→0 (race was real: `before_present` dropped the lock, next `tag` raced Intel's Present), BUT Present() balloons 40→105–154 ms (Intel generation needs next frame's tags; serializing tag behind Present stalls the pipeline): 9.2 fps vs 13.8 baseline. REJECTED in both forms. Sync path (lock held on same thread) regression-checked neutral; async stays env-gated off.
- Demand-burst wakeup fix + pressure-exceed gate (spike 1c629b4, deployed AF8D1050 incl. async code gated off): cargo test 425 pass; v19-control smoke confirms no prep regression (scene variance had mimicked one). Pressure gate untriggered in walking (refused=0) — pending city test with LARP_PRESSURE_EXCEED=1.
- Governor band raise 20,23→23,26: studied via `decide()` — inert in deep
  heavy scenes, slower recovery only. Not run.

## Method lessons (expensive, now permanent)
- Single 12-frame capture windows are idle-sway-dominated (same preset
  measured 2–3× apart across runs). Use multi-window pooled captures.
- Half-size captures erase RCAS sharpening detail. Judge sharpening full-res.
- Hitch-line medians are threshold-biased samples; compare by draws buckets.
- Walking-proxy fps does not transfer to city fps. Layer metrics (prep,
  present_ms buckets, refusals) do.
- Scene variance between any two runs can exceed ±30%; replicate or bucket.
