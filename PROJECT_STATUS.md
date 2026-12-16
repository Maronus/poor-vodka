# PROJECT STATUS — Vodka-4GB (GTA VI parkour on RTX 3050 Laptop)

_Last updated: 2026-12-16 (upstream v0.7.6 sync + VIctoryTrainer hosted start)._

## Current implementation
- Fork of Vodka **v0.7.6** (upstream `0f331e0`, merge `e3b641f`), branch
  `4gb-vram-063`, deployed exe (sha256
  `1B908CF9EC76D7E6D0780CC3153D4FD5E8BF3D93F50ECECD59E0803835ED090E`) in
  `%LOCALAPPDATA%\Vodka\vodka.exe`, hash-verified. Previous deployed exe backed
  up as `vodka.exe.poorvodka-075merge.bak` (`76ADC22C…`); older stock/fork
  backups beside the exe.
- ScriptHook VI hosted start (`apps/larp/src/scripthook.rs`) calls
  `victory_on_title_mapped` before title start; user env vars set
  (`VICTORY_SCRIPTHOOK=1`, `VICTORY_SCRIPTHOOK_DIR=%LOCALAPPDATA%\VIctoryTrainer`,
  `SHVI_EXPERIMENTAL_VEHICLE=1`). Verified live 2026-12-16: `shvi.log` shows
  `trainer.asi` + `victory_density.asi` load returned 0, core ready with 2
  plugins, overlay attached to the swap chain.
- Round 2 (Dec 2026) changed **zero Rust code** — all arms were runtime
  env/CLI/settings. Adopted: `LARP_THIN_THREADS=4`, `LARP_DLSS_PRESET=L`.

## Hardware (verified 2026-12-12)
Ryzen 7 7435HS (8c/16t, no hybrid cores) · RTX 3050 Laptop **4096 MiB**,
driver 617.14, max clocks 2100/6001 MHz · 24 GB RAM · display
**1920×1080 @ 144 Hz** · pagefile 12288 MB allocated (effective).

## Active profile (user launcher `play-vodka.ps1` + `settings.ini`)
720p output, DLSS Quality (848×480 internal, preset **L**, sharpening 0.1),
DLSS FG 3× (2 generated/frame, `frame_generator=dlss`), Reflex boost, RT
shadows off, all quality tiers low, texture
detail 2 levels down, stream budget 2000, dyn governor `20,23,0.35,0.75`
(draw-scale → density, DRS opt-in off), thin threads 4, shared copies auto.
Launcher tees all output to `Vodka\logs\vodka-<timestamp>.log`.

## Bottleneck ranking (city driving, evidence in EXPERIMENT_LOG.md)
1. **XeSS `Present()` block ~35–45 ms/frame** — generation-bound inside
   Intel's proxy chain; swap buffers and async presenter both disproven.
2. **GPU execution ~20–30 ms at 100% util** downtown (5–10k draws).
3. **Title CPU** (draw submission + layer prep ~4–6 ms; thin=4 minimized ours).
4. VRAM spill: card usage 4.4–4.8 GB vs 4.0 physical, thousands of
   `no_room` refusals in heavy sessions; caps fix refusals, not fps.

## Phase
Master programme wave 1: parallel specialist audits (CPU/GPU/VRAM/research/
benchmark-skeptic) → ranked code-level interventions → isolated spikes
(pass-shedding, Streamline init fix, hot shaders) → measured integration.
The old settings-arm loop is **closed** (§9 anti-loop).

## Known-good rollback
Stock exe + fork v18/v19 backups in the Vodka folder; latest pre-sync
v0.7.5-merge fork exe is `vodka.exe.poorvodka-075merge.bak` (`76ADC22C…`);
`settings.ini.pre-*.bak`, `play-vodka.ps1.pre-*.bak` beside configs.
