# DECISIONS

## Architecture
- **D1 — Stay on Vodka v0.6.3 base** (branch `4gb-vram-063`) until evidence
  triggers Track B/C (§5). Revisit after present-path audit.
- **D2 — v19 is the preserved known-good.** Any spike lands on a branch/
  worktree first; deployed exe replaced only after smoke + bucket evidence.

## Profile (current adopted, see PROJECT_STATUS.md)
- **D3 — XeSS FG 2× kept.** Native fps is frame-production-bound, not
  pacing-bound; FG-off halves displayed at equal native. FSR/MVFG rejected.
- **D4 — DLSS Quality + preset L + sharpening 0.1.** Pooled-capture evidence
  (EXPERIMENT_LOG). Balanced/0.2-sharpening remain F10 options for the user.
- **D5 — Thin threads = 4, always-ours translation.** Prep replicated;
  `auto` adapt proven blind to prep on this hardware.
- **D6 — Card-budget & shared-owned stay opt-in.** Both work mechanically;
  neither cleared the bar over the user's city-drive rejections.
- **D7 — Stream budget 2000.** 1400 rejected (refusals), 2600 inconclusive.

## Measurement
- **D8 — No adoption on single runs.** Bucketed medians + replicate for
  layer metrics; user city drives for city claims.
- **D9 — Launcher tees logs** (`Vodka\logs\vodka-<ts>.log`) so every manual
  drive is analyzable. (2026-12-12; backup `play-vodka.ps1.pre-log.bak`.)

## Process
- **D10 — Settings-arm loop closed.** Round 2/3 arms were exhaustive for
  env knobs; further effort goes to code-level spikes (pass-shedding,
  Streamline init, hot shaders) under §9 experiment lifecycle.
