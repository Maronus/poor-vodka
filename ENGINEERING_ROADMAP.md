# ENGINEERING ROADMAP

Target tiers (§7 of charter): T1 30 fps native — aspirational, not claimed;
T2 25–30 native; T3 best playable (upscaled output, honest internal-res
reporting). Every tier reports rendered vs generated frames separately.

## Track A — Optimized Vodka (active)
- [x] v0.6.3 rebase, manifest/demand-burst/governor (rounds 1–2, see log).
- [x] thin-4 + preset L adopted; swap-buffers, priority cap, defer-auto,
      Balanced-default, card-budget/shared-owned-default all rejected with
      measurements.
- [ ] **Pass-shedding spike**: classify passes by hash/GPU time via capture;
      env-gated skip of optional passes in host translation. Gate: GPU ms
      drop in heavy bucket without correctness breakage.
- [ ] **Streamline init fix**: root-cause "not set up"; prototype DLSS FG
      pacing comparison vs XeSS on identical scenes.
- [ ] **Hot-shader programme**: top hashes by exec time → targeted rewrites
      in `shader-replace/` or translator rules.
- [ ] VRAM structural work (from VRAM audit): pool/lifetime fixes beyond caps.

## Track B — Vodka redesign (conditional)
Triggered if Track A spikes fail twice on the same hypothesis (§9) or the
Present-path audit proves the XeSS-proxy design is the wall. Candidates:
blit-decoupled present, custom pacing inside `host.rs`, redesigned
submission path. Smallest vertical slice first.

## Track C — Independent implementation (conditional)
Triggered by architecture review. Research workstream evaluates credibility
(upstream LARP, ReCity, others). No blank-slate rewrite without a runnable
vertical slice beating a measured Vodka path (§5.4).

## Benchmark integrity (continuous)
Walking proxy is a *layer-metric* tool (prep/present buckets), not a city
fps oracle. City claims require user drives or the improved proxy protocol
from the benchmark-skeptic audit. Launcher now tees logs (`Vodka\logs\`)
so every user drive is analyzable.

## Blocked / needs user
- Reboot for pagefile: **done** (12288 allocated, verified).
- Manual city drives for final validation of adopted profiles.
- Physical F8 for Medal clips (synthetic F8 doesn't register).
