# ARCHITECTURE — poor-vodka fork

Base: upstream Vodka (skuza-oss/vodka) v0.6.3. Workspace members used here:
`apps/larp` (binary `vodka.exe`, CLI incl. `--stream-budget/--card-budget`),
`crates/larp-gpu` (host D3D12 device, pipelines, cardmem, xefg, streamline,
dlss, capture), `crates/larp-hle` (title HLE modules, settings/dyn governor,
placement), `crates/larp-shader` (DXIL→DXIL translator), `crates/larp-game`,
`crates/larp-core`.

## Frame path (one world frame)
Title threads record D3D12 lists → `list/thin.rs` writes calls down,
translator threads (default: ours, count `LARP_THIN_THREADS`) translate to
host lists → host executes on graphics/async-compute queues → upscaler
(DLSS via NGX in `dlss.rs`) → `host.rs` present: XeSS FG proxy chain
(`xefg.rs`, Intel swap chain wrapping our desc) generates interpolated
frames inside `Present()`. Present time is metered as `present_ms`;
`gpu_wait_ms` = fence waits; `prep_ms` = layer prepare (descriptor/heaps).

## Presentation / FG routes
- **XeSS FG 2× (active profile)**: Intel proxy swap chain from our desc;
  `BufferCount` from `buffers()` (`LARP_SWAP_BUFFERS` when XeSS asked).
  Generation happens synchronously in `Present()` — measured 35–45 ms.
  Async presenter spike failed (XeSS generation errors off-thread).
- **Streamline/DLSS FG**: "not set up" in every log despite MFG unlocker
  loading — root cause under audit (GPU workstream).
- FSR FG: measured worse (GPU +15 ms). MVFG/DLSS-G: GPU ~180 ms, rejected.

## Memory
`cardmem.rs` budgets pools (Geometry/Streamed/Textures/Copies/Alias/FedHeap…)
against adapter memory; `--card-budget` caps the layer budget.
`ownedslab.rs`: host copies in system-memory ("shared") heaps under 6 GiB
with per-buffer fallback (`LARP_SHARED_OWNED` fixes the breaker).
`pager.rs`: streamed-texture categories from `--stream-budget`.
Card usage in heavy sessions exceeds 4 GiB physical (spill), with
`no_room` refusal counts in the thousands.

## Pipelines
Warm manifest identity excludes the executable hash (fork fix) with legacy
stock fallbacks; lazy compile + VRAM-aware throttle + idle eviction +
demand-burst (all steady workers drain while a title thread waits).
Never purge DXCache/pipeline caches casually (manifest ~83k pipelines).

## Governor (`larp-hle/src/settings.rs`, `dyn_lod`)
Median-frame-time windows (24 frames/2 s). Steps: draw scale ×0.75/×0.87
down to floor, then crowd/traffic density ×0.85 to 0.10, then (opt-in
`LARP_DYN_RES`) render scale to 1/3. Recovery reverse order, slow.
File/env-fixed fields are never overridden by the governor.

## Fork-only changes vs stock Vodka (summary)
Shared-copy placement + breaker fix; pipeline throttle/eviction/demand-burst;
manifest identity fix; stream-category floor ≤6 GiB cards; dyn governor
(+density coupling); fed-heap flagless routing opt-in. Details + measured
evidence: `FORK-4GB.md` (measured table) and `EXPERIMENT_LOG.md`.
