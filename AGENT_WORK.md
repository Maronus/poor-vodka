# AGENT WORK — specialist assignments

Lead integrator: main session. Rules: read-only audits first; no two agents
write the same files; spikes land in worktrees/branches; single GPU — never
run game benchmarks concurrently.

## Wave 1 (launched 2026-12-12, read-only audits)
| Role | Scope | Status |
|---|---|---|
| CPU/Runtime | thin lists, pipeline workers, placement, present thread | running |
| GPU/Present | Streamline init failure, XeSS Present mechanism, blit-decoupled present feasibility | running |
| VRAM/Memory | pool accounting vs physical, no_room costs, lifetime/fragmentation | running |
| Independent Research | upstream Vodka/LARP latest, ReCity et al., Track B/C credibility | running |
| Benchmark Skeptic | walking-proxy divergence, valid metrics, improved city-proxy protocol, 1%-low parsing prototype | running |

## Integration pipeline for findings
audit report → ranked spike list (lead) → skeptical review → isolated
worktree prototype → cargo test → smoke (bucketed) → user drive if city
claim → merge or revert → log in EXPERIMENT_LOG.md.

## Historical arms (closed, see EXPERIMENT_LOG.md)
Rounds 1–3 env/settings arms complete. Preset frontier closed:
K pooled MAD 3.04 / L 1.61 / M 3.25 (44 pairs each) — **L stands**.
