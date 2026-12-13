# AGENT WORK — specialist assignments

Lead integrator: main session. Rules: read-only audits first; no two agents
write the same files; spikes land in worktrees/branches; single GPU — never
run game benchmarks concurrently.

## Wave 1 (launched 2026-12-12, read-only audits)
| Role | Scope | Status |
|---|---|---|
| CPU/Runtime | thin lists, pipeline workers, placement, present thread | **done** — see findings below |
| GPU/Present | Streamline init failure, XeSS Present mechanism, blit-decoupled present feasibility | **done** — see findings below |
| VRAM/Memory | pool accounting vs physical, no_room costs, lifetime/fragmentation | **done** — see findings below |
| Independent Research | upstream Vodka/LARP latest, ReCity et al., Track B/C credibility | **done** — see findings below |
| Benchmark Skeptic | walking-proxy divergence, valid metrics, improved city-proxy protocol, 1%-low parsing prototype | **done** — see findings below |

## Integration pipeline for findings
audit report → ranked spike list (lead) → skeptical review → isolated
worktree prototype → cargo test → smoke (bucketed) → user drive if city
claim → merge or revert → log in EXPERIMENT_LOG.md.

## Historical arms (closed, see EXPERIMENT_LOG.md)
Rounds 1–3 env/settings arms complete. Preset frontier closed:
K pooled MAD 3.04 / L 1.61 / M 3.25 (44 pairs each) — **L stands**.

## Wave-1 findings (VRAM audit, 2026-12-12)
- `no_room` = mip compaction failures (cumulative), not allocation failures: a permanently-failing compaction loop vs 5-pool heap fragmentation (32 MiB heaps released only when empty). `--card-budget` quieted it by changing trigger conditions, not by fixing it.
- Both demand-relief valves are **inert at texture_detail=2**: pressure thinning (`band_drop` always 2) and elastic budget (frozen when over target). Refusals occur; nothing reduces demand.
- Geometry pool is ungated in code (no budget check in pieces/sparse paths); Copies made early keep card residence forever (no demotion path).
- `card_mb` 4.4–4.8 GB = committed charge incl. ~1/3 non-resident (WDDM spill); unnamed driver/pipeline residual is invisible to budget gates.
- Spike queue (ranked): R1 pressure may exceed player drop by 1 when refusal-driven (cardmem.rs) → R3 compaction cooldown + cross-pool relocate (+16 MiB block A/B) → R2 geometry chunk gate past target → R4 LOW residency priorities for geometry/copies heaps.

## Wave-1 findings (GPU/Present audit, 2026-12-12)
- Streamline never failed: XeSS selection **skips `streamline::init()` by policy** (host.rs:1856 guard). All DLLs present/signed/version-matched (2.14.16). The 'not set up' log is the never-initialized fallback string.
- MFGUnlocker proxies Intel's chain even in XeSS runs (its own log) — env-only A/B launched (unlocker-off arm).
- XeSS `Present()` 35-45ms = Intel-internal generation sync + flip pacing; scales with draws. Async-presenter failure has a code cause: `before_present` drops the RUNNING lock before `Present`, so next frame's `tag()` races Intel's in-flight Present. Fix candidate: hold lock across before->Present->after in presenter thread (gated spike).
- DLSS-G via Streamline is the only async-Present generator (Streamline paces on own thread) but prior arm collapsed GPU ~180ms (Ampere software OF + VRAM spill + flip metering suspects). One controlled retest with VRAM headroom is queued.
- Blit-decoupled XeSS present: infeasible as framed (no generate-into-texture API in used surface). Waitable-object forwarding unknown.

## Wave-1 findings (benchmark skeptic, 2026-12-12)
- Walking proxy: avatar pins on geometry, governor floors in ~35s via spawn transient and never recovers, streaming pressure ~0 after min 1, GPU duty ~30%. It validly measures layer metrics (prep/present buckets, pools, failures, static image) — NOT city fps/lows, GPU-bound scaling, density dynamics, compile-under-traversal, thermals.
- Stats flaws fixed: arch0 had no in-world filter (menu pollution, 'gpu>100ms' mislabel = 1s-sample count); hitch medians are dt>=65ms-censored (estimand shifts with arm fps).
- Exact tail metrics now computable from existing logs (`tail_stats.py`): thin4b 1% low 11.6 / 0.1% low 7.9 fps vs host median 18.2; deferauto ranks 2nd by median but 4th by 1% low (7.8, 181 frames >100ms). Keep LARP_HITCH_MS=65.
- Past FORK rows resting on walking-only evidence are reclassified as hypotheses (band +0.6, density no-benefit, thin-4 9k+ magnitude, preset-L driving flicker). City claims need bucket-matched replicates + human fixed-route drives (logs now teed by launcher).
- Improved proxy queued: rotating-camera walking script (menu-script-rotate.txt) + scouted vehicle boarding protocol; discard rules pre-registered (screenshots + copies/frame signature).

## Wave-1 findings (CPU/Runtime audit, 2026-12-12)
- Placement module is inert-by-design on this symmetric 16T CPU (nothing binds; frame/background thread registration never happens). FTZ/DAZ on title threads is the real banked win. Not recommended: custom affinity partitioning (thin=4 evidence points at runnable-thread count, not LP choice).
- **Demand-burst wakeup bug (code-proven):** entering `wait_for` (IN_WAIT 0->1) does not notify parked workers; a single notify_one can be consumed by a worker that then declines (demand still 0), leaving workers 3-5 asleep while the title thread compiles inline. Fix: notify_all on 0->1 transition + priority re-sync after `next()` returns before `make()`.
- Untested env paths with telemetry already in place: `LARP_SUBMIT_AHEAD=1` (prep overlap, own 5s line), `LARP_IN_WORLD_PIPELINE_WORKERS=3`, `LARP_OPT_RELEASE_HELD=1`, `LARP_THIN_PRIORITY=normal`. Prep-mechanism arms ARE validly measured by the walking proxy (unlike city-fps arms).
- Spike queue: (a) demand-burst wakeup fix (code, worktree wave1-quickwins), (b) VRAM R1 pressure-exceed gate (env-gated, same worktree, A/B without rebuild), (c) SUBMIT_AHEAD smoke A/B.

## Wave-1 findings (independent research, 2026-12-12)
- Upstream Vodka main == v0.6.3 tag (released today); fork is 40 ahead / 0 behind. No upstream fix exists to pull for FG pacing/VRAM/submission.
- No credible alternative beats Vodka on 3050-4GB today: LarpCity (sibling, same lineage; headline 4GB fix already in our base), VIctory-LITE (technique donor), Tequila (Vodka fork tuned for 16GB), VCStore (~1fps on 4090, idea donor), ReCity (pre-boot, Vulkan recomp, years out), ScarLight (Linux/RADV), no native PC build (single-source, unconfirmed).
- **Verdict: Track A+** — stay on Vodka fork; cherry-pick env-gated, one at a time: LarpCity `f0a37ea` pager WDDM-local-budget floor (M, first) -> `c9d026b` PresentX wait scoping (S) -> `62cdad9` HostList/TLS lock reduction (M) -> `7b84ad1` fed-heap early send (M, careful) -> Tequila switches `LARP_THIN_LARGEST_FIRST`, `LARP_RT_BATCH_COPIES`, `LARP_MIP_HEAP_INDEX` (S each) -> VIctory-LITE mip-dim cap + barrier coalescing (M). All GPL-3.0 compatible. Track B/C deferred with written triggers; ReCity = monitor only.
- Flags: third-party perf claims unverified (not benchmarked here); Tequila exact diff not enumerated; VIctory-LITE skip-hashes unverified against Vodka hash space; Take-Two DMCA risk applies to all candidates.

## Spike status (wave1-quickwins worktree)
- 1c629b4 demand-burst wakeup + pressure-exceed (env-gated): built, tested (425 pass), deployed, regression-checked vs v19 control. Pressure arm inconclusive in walking (never triggers); needs city drive with gate on.
- 73a347d async-presenter lock fix: REJECTED by measurement (failures 0 but Present 105-154ms, 9.2fps). Code stays gated behind LARP_ASYNC_PRESENT (default off); sync path verified neutral.
- DLSS-G retest: REJECTED (present 0.9ms but prep 11.1/thin 7.7/GPU 31.9ms, SL allocates 4018MB over budget).
- Next: LARP_CARD_TIMES=1 pass profiling (release build, no diagnostics needed) -> pass-shed spike design; cherry-pick 62cdad9 assessment; SUBMIT_AHEAD env A/B queued.

## Card-times profile (walking heavy scene, LARP_CARD_TIMES=1)
- Marked GPU draw work is only ~2.3 ms/frame (top pipelines ~1.3 + 0.5 ms; compute ~0.1 ms). Queue time is dominated by gaps: 'between lists' ~14 ms + 'submission not yet sent' 11-14 ms — the GPU starves while the submit thread sits in XeSS Present. Host 'GPU ms' (~27) is queue-busy wall time incl. gaps.
- Consequence: **pass-shedding deprioritized** (ceiling ~2 ms/frame in this regime). Top pipeline hashes are translator output, not shader-replace files. City GPU-100% regime may differ; walking cannot measure it.
- Remaining overlap lever under test: LARP_SUBMIT_AHEAD=1 (prep overlap; own telemetry line). Then cherry-pick 62cdad9 (HostList locks) assessment.

## Stopped 2026-12-12 night (user shutdown; resume tomorrow)
- Deployed exe: spike `165C6862` (= spike/wave1-quickwins HEAD 0a890d4: demand-burst fix + pressure gate + async lock code gated off + largest-first + compaction cooldown gate). v19 backup `vodka.exe.poorvodka-v19.bak` for rollback.
- Launcher profile: preset L, thin-4, THIN_LARGEST_FIRST=1 (adopted; same-exe A/B dt 72.4 vs 75.3 @6-9k). COMPACT_COOLDOWN and PRESSURE_EXCEED remain env-off in code.
- In flight at stop: cooldown ON smoke (fast harness) — rerun on resume; then OFF control same exe. Metrics: no_room rate, moved bytes, prep, tail lows.
- Queue: cooldown verdict -> submit-ahead already rejected -> cherry-pick 62cdad9 assessment -> THIN_LARGEST_FIRST city validation; user city tests pending: PRESSURE_EXCEED=1 drive, preset-L flicker judgement, thin-4 delay feel.
- Goal paused by user instruction; resume with /goal resume tomorrow.

## Cherry-pick 62cdad9 reassessment (2026-12-13)
- list7 reuse: ALREADY in our base (HostList.list7, cast at creation; mesh dispatch already uses it).
- keep_pipeline single-lock: largely superseded upstream by State-side noted_pipelines dedup + keep_unk batching (single-lock drain via keep_batch). Port would save little.
- TLS SentObjects (per-submission HashSet -> TLS scratch): only remaining piece; one allocation per submission — marginal, deferred.
- Conclusion: 62cdad9 mostly already upstream. Deprioritized; next code targets are VRAM R2 (geometry gate) / R4 (residency priorities) and Tequila RT_BATCH_COPIES + MIP_HEAP_INDEX switches.
