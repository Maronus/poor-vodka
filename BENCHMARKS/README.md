# BENCHMARKS

## Harness
- `%LOCALAPPDATA%\Temp\opencode\smoke.ps1` — launches deployed `vodka.exe`
  with profile envs, drives menus via `LARP_INPUT_SCRIPT`
  (`menu-script.txt` walk / `menu-script-static.txt` standing), 600 s,
  writes `%TEMP%\smoke-vodka-combined.log`.
  Overrides: `smoke-extra-env.txt` (KEY=VALUE lines),
  `smoke-extra-args.txt` (extra CLI args), `SMOKE_STREAM_BUDGET`.
- Stats: `arch0_stats.py` (host-line medians + draw buckets),
  `hitch_stats.py` / `hitch_buckets.py` (present/prep/gpu_wait by draws),
  `capture_diff.py` (PNG temporal MAD / changed-px / Laplacian sharpness).
- Archived logs: `%TEMP%\opencode\smoke-*.log`, captures `cap-*/`.

## Configurations (never conflate)
- **A — True native**: 1080p output, 100% internal, no upscaling/FG/DRS.
  Reference only; expected far below playable on this machine.
- **B — Native output + upscaling**: 720p/1080p output, DLSS Quality
  internal documented, FG off. (Not yet systematically measured.)
- **C — Best playable (current profile)**: 720p out, 848×480 DLSS Quality
  preset L, XeSS FG 2×. Displayed fps always reported alongside native.

## Validity rules
- Walking proxy measures layer metrics validly (prep, present buckets,
  refusals, stalls); city fps claims require user drives (logs now teed
  to `Vodka\logs\`) — see benchmark-skeptic audit for improved protocol.
- Report median + p1-style lows where available; bucket by draws;
  replicate layer-metric wins.
- One GPU: never overlap benchmark runs.
