# AGENT WORK — specialist assignments

Lead integrator: main session. Rules: read-only audits first; no two agents
write the same files; spikes land in worktrees/branches; single GPU — never
run game benchmarks concurrently.

## Wave 1 (launched 2026-12-12, read-only audits)
| Role | Scope | Status |
|---|---|---|
| CPU/Runtime | thin lists, pipeline workers, placement, present thread | running |
| GPU/Present | Streamline init failure, XeSS Present mechanism, blit-decoupled present feasibility | running |
| VRAM/Memory | pool accounting vs physical, no_room costs, lifetime/fragmentation | **done** — see findings below |
| Independent Research | upstream Vodka/LARP latest, ReCity et al., Track B/C credibility | running |
| Benchmark Skeptic | walking-proxy divergence, valid metrics, improved city-proxy protocol, 1%-low parsing prototype | running |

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
