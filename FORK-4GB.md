# poor-vodka — Vodka tuned for 4 GiB cards

Fork of [skuza-oss/vodka](https://github.com/skuza-oss/vodka), originally
branched at v0.5.5 (`8c65543`), now on branch `4gb-vram-063` synced to
upstream **v0.7.6** (`0f331e0`, merge `e3b641f`). Goal: run well on 4 GiB
laptop GPUs (RTX 3050 class), where the layer's defaults — tuned for 6–8 GiB
cards — spill card memory into shared memory and starve streamed texture loads.

Latest upstream sync (2026-12-16): merged v0.7.6 and kept the fork deltas
(exe-excluded manifest identity, card-headroom compile throttle fold) on top
of upstream's `job.prepare()` and settings changes. Added ScriptHook VI hosted
start (`apps/larp/src/scripthook.rs`) before title start, so VIctoryTrainer
2.2.0 (`trainer.asi` under
`%LOCALAPPDATA%\Vodka\mods\VIctoryTrainer\shvi\`) loads
`victory_on_title_mapped`; `VICTORY_SCRIPTHOOK=1` +
`VICTORY_SCRIPTHOOK_DIR=<profile folder>` selects it explicitly, and the
default profile is auto-detected when unset. The launcher's own updates
install the stock `vodka.exe` and drop the hook; after a launcher update,
redeploy the fork exe (kept beside it as
`vodka.exe.poorvodka-076trainer.bak`; trainer files under `mods\` are not
touched).

## What changes vs stock Vodka, and why

1. **Host copies in system memory on cards under 6 GiB** (`ownedslab.rs`,
   `LARP_SHARED_COPIES=auto|1|0`, default `auto`).
   The small host copies of GPU-owned memory were placed in card heaps.
   On a 4 GiB card that is ~635 MB of the scarce resource; in upload
   (system-memory) heaps the card reads them over the bus instead, and the
   streamed textures get the room. `=0` restores card placement for A/B.

2. **Bulk pipeline compilation also throttles on low card headroom**
   (`pipeline/make.rs`). The existing throttle only watched Windows
   commit/RAM. On a 4 GiB card, compiled pipelines fill the card's budget
   long before commit runs low, and unthrottled cold compiles push the card
   into shared-memory spill. Makers now also throttle to 2 workers when
   card free space falls under 512 MiB, resuming at 768 MiB — never to
   zero, so compilation always progresses.

3. **Stream-category floor of 1800 MiB on cards of 6 GiB or less**
   (`pager.rs`). The auto category target was a third of the process
   budget — ~1300 MiB on a 4 GiB card — which starves streaming into
   refusal loops. The floor never exceeds the lesser of process budget
   and physical memory, and explicit `--stream-budget` still wins.

4. **Idle pipeline eviction under card pressure** (`pipeline/make.rs`).
   When the compile throttle engages on low card headroom, idle kept
   pipelines (made, not queued, registry as sole owner) are evicted
   oldest-first, releasing their host pipelines on the card so makers
   keep progressing instead of waiting for memory nothing frees.

5. **Warm manifest survives a different executable** (`pipeline/manifest.rs`).
   The manifest identity hashed the executable file, so any fork or rebuild
   discarded the warm cache and recompiled ~83k listed pipelines. The exe
   is out of the identity (translator settings, replacements, samplers,
   runtime modules and description-affecting env still are), with a
   one-time legacy fallback for manifests written by stock Vodka v0.5.5.
   `LARP_SHARED_COPIES` is runtime-only for identity purposes.

6. **Dynamic draw-distance governor** (`larp-hle/settings.rs`,
   `LARP_DYN_LOD=low,high,min,max`). Vodka had no governor; the
   `draw_scale` pick now follows the frame rate through the existing
   commit path (`lod_scale`, `grass_lod` and inverse
   `small_cull_threshold` together), stepping down harder far under the
   band and recovering slowly above it. Unset: on with `18,21,0.5,0.75`
   under 6 GiB. Fields fixed by file/env are left alone. Decisions average
   the window; a median-of-window variant is future work.

7. **Fed-heap buffers in system memory** (`host.rs`, `shadow.rs`). The fed
   heap's buffers (written by the feed's copies, read by shaders) are
   created flagless in upload heaps while fed sharing is on, falling back
   to the card-heap UAV path on any refusal. Unlike item 1's owned
   copies — which the breaker disables after the first refused UAV
   placement — fed buffers are the copy class that can actually live in
   system memory, at the cost of GPU reads over the bus. Direct
   comparison showed no benefit (fed-on and fed-off static runs both
   ~5.2 fps under the changed scene conditions), and line placements
   into a shared heap initially failed on the unordered-access flag
   (now routed through the same flagless creation). Fed sharing is
   therefore opt-in only via `LARP_SHARED_COPIES=1`; auto leaves fed
   buffers on the card.

Already present in stock Vodka and kept: residency alias-pool priority
for cards under 10 GiB, pager refusal backoff, commit/RAM compile
throttle, warm pipeline manifest, auto stream-budget scaling.

## Measured results (RTX 3050 Laptop 4 GB, automated runs)

Settled segments from `play.log` host lines (native = rendered fps;
displayed = XeSS FG pictures shown). Scenes vary by run (spawn vista vs
walking street), so treat cross-run comparisons as indicative.

| Run | Config | Native fps | GPU ms | Draws | Displayed |
|---|---|---|---|---|---|
| fork v3 walk | 720p DLSS perf, RT low, no governor | 4.4 | ~185 | 9,840 | — (FG off) |
| + governor (floor 0.5) walk | as above + dyn governor | 10.8 | ~54 | 7,240 | — (FG off) |
| + RT shadows off, static spawn | XeSS FG 2x | 14.6 | ~26 | 3,663 | 27.4 |
| static replicate | same | 13.0 | ~32 | 5,642 | ~26 |
| Ultra perf + floor 0.35 (walk) | rejected | 7.4 | ~110 | 4,505 | — |
| MVFG/DLSS-G arm (static) | rejected: GPU ~180 ms | 4.7 | ~180 | 5,600 | ~9.4 |
| floor 0.25 (static) | rejected: near LODs cost more per draw | 5.1 | ~90 | 4,956 | 10.1 |
| fed upload on (static) | confounded by scene change | 5.2 | ~87 | 5,606 | 10.0 |
| fed upload off, v7 (static) | same scene class as fed-on | 5.2 | ~87 | 5,606 | 10.0 |
| RT-off replicate, v8 (static) | fed off, line-placement fix in | 12.6–12.9 | ~31 | ~5,740 | 24.7 |
| RT-off + median governor (walking) | v9, stick-walk script | 12.9 settled end | ~30 | ~5,200 | 28.5 |
| governor floor 0.35 + perf (walking) | no better than floor 0.5 | 12.9 | ~30 | ~6,400 | ~25.8 |
| crowd/traffic density 50% (walking) | no benefit | 11.5 | ~35 | ~7,730 | ~23 |
| async compute on (walking) | neutral, reverted to default | 13.3 | ~28 | ~5,670 | 26.7 |
| 30-min soak (walking, final profile) | stable, no collapse; end segment fastest (lighter area + governor recovery) | 15.2 med, 15.7 end | ~25 | ~3,950 | 31.0 |
| VRS on (walking) | neutral, reverted to default | ~15.5 settled end | ~25 | ~3,700 | ~31 |
| v10 on Vodka v0.6.1 + demand-burst workers (walking) | fork rebased to v0.6.1; while a title thread waits on a pipeline, all steady compile workers drain at normal priority (was: 2-3 capped, below-normal). Only 3 stalls >50 ms in the whole run (max 208 ms) vs 1,663 (max 2.4 s) in the earlier cold-cache run | 15.5 med | ~21 | ~5,550 | 30.8 |
| v10 + `LARP_HEAP_DIRECT=1` (walking) | fed heap in CPU-mapped card memory, announcements written in place: prep halves (7.5 -> 3.5 ms) even at +50% draws; heavier scene run, fps not comparable | 13.3 in heavier scene | ~24 | ~8,450 | 26.4 |
| v10 + `LARP_HEAP_DIRECT=1` replicate (walking) | prep effect did not replicate (6.0 med, 7.5 second-half); 42 stalls (max 524 ms, heavier/newer area) vs 3 at baseline; rejected, stays at upstream default off | 14.1 med | ~21 | ~6,220 | 28.2 |
| v11 FG off (walking) | XeSS pacing's ~40 ms Present block collapses to 0.7 ms but reappears as GPU-fence wait (32 ms): native fps unchanged (14.4 vs 15.5), displayed halves. Frame production, not pacing, is the cost. FG stays on in the profile; off trades smoothness for lower delay at equal native fps | 14.4 med | ~19 med (30 second-half) | ~5,640 | = native |
| v11 demand-burst gate | `LARP_DEMAND_BURST=0` restores pre-fix caps/priority (default on); runtime-only for manifest identity. Unit test added | — | — | — | — |
| DLSS Quality + sharpening 0.3 (walking, v11) | user's flicker/noise complaint: 480p internal vs 360p. No measurable cost in this run (scene variance ±), kept | 15.9 med | ~20 | ~5,540 | 31.4 |
| v12 density-coupled governor (walking) | at the 0.5 scale floor the governor steps crowd+traffic density to 0.25 and holds; draws unchanged in this low-ambient scene, no harm; targeted at city traffic load. `LARP_DYN_DENSITY=0` opts out; file/env-fixed densities are left alone | 16.4 med | ~19 | ~5,550 | ~32 |
| FSR FG 2x instead of XeSS (walking) | present block does not move to Present (0.0 ms) but to gpu_wait (35.7 ms); native fps same, GPU +15 ms, prep +4 ms. XeSS FG stays | 15.6 med | ~34 | ~5,880 | ~31 |
| aggressive governor band `20,23,0.35,0.75` (walking, v12) | scale floors at 0.35, density at 0.25; +0.6 fps over the 18,21,0.5 band, adopted into the launch profile | 17.0 med | ~19 | ~5,440 | ~34 |
| 30-min soak, final v12 profile (walking) | stable: fps thirds 16.5 -> 15.0 -> 14.9 (arrival transient then plateau, not decay), governor only 17 changes in 30 min (scale 0.35 / density 0.25 held, no oscillation), card-memory pools flat, 0 stalls, 0 frames with GPU >100 ms | 15.1 med | ~23 | ~5,430 | ~30 |
| Ultra Quality upscaling (walking, v12) | 554p internal in a light-draws run (4,050): fps only matched the Quality runs at 5,440 draws, so per-draw cost is higher; reverted to Quality for worst-case (city) headroom | 16.4 med | ~23 | ~4,050 | ~33 |
| wandering-walk proxy for city load (v12) | open-loop veering script (`menu-script-heavy.txt`): avatar stayed in light areas (draws p50 4,000, max 5,131, no frames ≥6,000), fps 17.5 med, 0 stalls, density floored at 0.25. Automation cannot reproduce city traffic; that validation needs a human drive on v12 | 17.5 med | ~21 | ~4,000 | ~35 |
| user city drive on v12 (human, ~42 min log) | density governor engaged in traffic (min 0.25) and recovered to 0.73 in light areas; heavy-draw (≥6,000) frames median 11.9 fps; 42 stalls max 620 ms (~1/min, first-visit zones). User: stable, no stutter, some flicker/noise, delay improved but still noticeable | 13.8 med (p10 11.2) | ~23 | ~3,740 med | ~27 |
| v13 density floor 0.10 (walking smoke) | floor reached in-scene (34 decisions, min 0.10); heavy-draw bucket 13.6 fps (heavier scene than v12 smokes); 4 stalls max 301 ms. Sharpening 0.15 in profile for the flicker/noise judgement (human-only) | 15.5 med | ~20 | ~3,900 med | ~31 |
| v14 on Vodka v0.6.3 (walking smoke) | rebase: upstream shared-heap path merged with our <6 GiB policy; sharpening 0.1 now registers (0.15 was silently ignored by the discrete-step parser). Card memory still spills: end card 4,806 MB vs budget 2,914, no_room 6,510 in 10 min | 16.2 med | ~20 | ~2,940 med | ~32 |
| `--card-budget 2600` (walking smoke, v14) | VRAM-fit arm: layer budget capped at 2600 MB. Refused allocations collapse 6,510 -> 43, stalls 0, heavy-scene fps 12.8 at 7,245 draws (baseline heavy bucket 11.2, n=3). Adopted into the launcher script | 12.8 med (heavy scene) | ~21 | ~7,245 | ~26 |
| `--stream-budget 1400` on top (walking smoke, v14) | streamed pool smaller (775 vs 837 MB) but refusals rise 43 -> 417, no fps gain; rejected, launcher keeps 2000 with the card cap | 13.9 med (lighter scene) | ~18 | ~4,310 | ~28 |
| DRS governor stage (walking smoke, v16) | render scale steps 0.667 -> 0.333 after draw-scale and density floor out (cooldown 6 decisions, ask_scale live). Engages as designed; no fps gain in this draw-bound scene (12.8 @ 6,827 draws) — it targets GPU-bound downtown (user shot: GPU 100%) | 12.8 med | ~22 | ~6,830 | ~26 |
| shared-owned breaker fix `LARP_SHARED_OWNED=1` (walking smoke, v17) | the old breaker disabled shared copies for the whole run on the first refused buffer; now per-buffer fallback to card slabs, sharing stops only after 32 refusals (never tripped in smoke). Copies pool 697 -> 471 MB, card 4,832 -> 4,504 MB, GPU unchanged, 0 stalls. Adopted into the launcher | 15.1 med | ~17 | ~4,700 | ~30 |
| user session: RR on + sharpening 0.2 + frame-rate 40 (v19, human) | user-reported worse ("horrible frame drops"): hitch present median 50.6 ms (vs ~37 baseline), heavy frames 9.0 fps. RR/40fps combo reverted by us after the session | 12.2 med | ~20 | ~4,220 | ~24 |
| rollback baseline (walking smoke, v19) | DRS opt-in only, shared-owned and `--card-budget` removed from launcher, settings restored (RR default, sharpening 0.1, frame-rate 60). This is the user-approved stable configuration | 13.0 med (heavy scene) | ~27 | ~5,300 | ~26 |
| `LARP_THIN_THREADS=4` (walking smoke, v19) | recording translators 8 -> 6 (correct env is `LARP_THIN_THREADS`; `LARP_THIN_CORES` is the priority/pcore flag). Heavy scene: fps 13.5 vs 12.8 at ~6,900 draws, prep 5.3 vs 6.0 ms, thin p95 unchanged, 0 stalls. Adopted into the launcher | 13.5 med | ~25 | ~6,800 | ~27 |
| `LARP_THIN_THREADS=4` (walking smokes x2, v19) | translators 6 -> 4: hitch prep by draws bucket replicated twice (3-6k: 3.8-3.9 ms vs 6.8 thin-6; 9k+: 8.7-10.0 vs 14.1), thin_wait still 0.0, dt @9k+ 81.7 vs 88.2. Fewer translators leave the title's own threads room on 8 physical cores. Adopted into the launcher (supersedes thin-6 row above) | 19.2/17.5 light scenes | ~15-19 | buckets above | ~35-39 |
| title priority cap `LARP_TITLE_PRIORITY_MAX=1` (walking smoke, v19) | rejected: engaged (log line) but neutral-to-slightly-worse vs uncapped thin-4 (prep @3-6k 4.8 vs 3.8-3.9 ms, dt equal). Default unclamped on 16T kept | — | — | buckets in smoke-prio log | — |
| DLSS preset capture study (static camera smokes, v19) | method finding first: single 12-frame capture windows are idle-sway-dominated (same preset K measured MAD 5.76 then 2.74 across runs; L 1.97 then 6.48) and half-size captures erase RCAS detail. Multi-window pooled captures (4x12 frames, 44 consecutive pairs, identical watcher) are the comparable unit | — | — | 44 pairs/arm | — |
| preset L pooled (static capture) | MAD 1.61, changed-px 2.0%, sharpness-med 632 vs preset K pooled MAD 3.04, 7.2%, 320. GPU neutral (bucket gpu_med 22.8 vs 22.2 @3-6k draws). ADOPTED `LARP_DLSS_PRESET=L` in launcher; M single-window (MAD 3.76, sharp 1434) not pooled-compared | 14.9 med (static scene) | ~15-23 | ~3,900 | ~30 |
| sharpening 0.2 at preset L, full-res capture | sharper in every window (sharp-med 570 vs 171 @0.1) but temporal chatter returns: MAD 2.97 vs 1.71 (+74%), changed-px 7.4% vs 2.8%. Kept 0.1 (flicker was the complaint); 0.2 stays F10-toggleable | — | — | — | — |
| Balanced upscaling 0.58 (walking smoke, v19) | render 736x416 engaged: heavy scene 13.3 fps @6,615 draws, gpu_med 22.9 — same as Quality thin-6 heavy (13.5 @6,800). Draw/present-bound scenes gain nothing; image cost everywhere. Rejected as default, F10-toggleable | 13.4 med | ~23 | ~6,616 med | ~27 |
| `--card-budget 2600` retest, clean profile (walking smoke, v19) | engaged; refusals collapse (final no_room 271 vs 8,135 in the heavy user session, 2,207 in a walking baseline), 0 stalls, but no fps gain in the walking proxy (14.1 @3-6k draws, present-bound). NOT re-adopted: the user's city-drive rejection (confounded session) still outranks the proxy nil; stays a documented opt-in | 14.1 med | ~17 | ~4,571 med | ~28 |
| `LARP_SHARED_OWNED=1` retest, clean profile (walking smoke, v19) | Copies pool 454 MB (vs ~646-726 baseline; breaker fix works, card 4,394 MB) but gpu_med up at matched draws (18.2 vs 15.7 @3-6k, fps 14.4 vs 18.2): system-memory reads over the bus eat the VRAM gain. NOT re-adopted; corroborates the user city verdict. Opt-in only | 14.5 med | ~18 | ~3,340 med | ~29 |
| `LARP_DEFER_LISTS=auto` (walking smoke, v19) | rejected: adapt kept the title's threads in all 12 verdicts (score ratios 0.97-1.07 never clear its 3% margin for ours), but prep rose 3.6 -> 5.3 ms and bucket fps fell (14.4 vs 18.2 @3-6k). Adapt scores frame time, which the ~35 ms Present block drowns out — it cannot see the prep regression. Always-ours (thin-4) kept | 15.2 med | ~17 | ~3,453 med | ~30 |
| governor band raise 20,23 -> 23,26 | studied, not run: `decide()` steps x0.75 below low-3 and x0.87 below low, so in deep-heavy scenes (<17 fps) both bands floor identically; a raise only delays recovery in 17-26 fps mid scenes. Predicted neutral-to-worse from the code; band 20,23,0.35,0.75 kept | — | — | — | — |
| swap buffers 3 `LARP_SWAP_BUFFERS=3` (walking smoke, v19) | rejected: hitch `present_ms` by draws bucket 27.9/30.3/37.8/42.7 (0-3k/3-6k/6-9k/9k+) vs buffers=2 baselines 33.4/34.6/35.1/43.4; `gpu_wait` heavy lower but dt unchanged (84.9 vs 83.1 @6-9k). Host fps_med 19.3 was a light scene (2,470 draws), not comparable | 19.3 (light scene) | ~19 | ~2,470 med | ~39 |
| swap buffers 4 `LARP_SWAP_BUFFERS=4` (walking smoke, v19) | rejected: no dose-response vs 3 (present 27.6/43.1/41.8/41.3; heavy buckets rise with buffer count, dt flat ~81-84). The ~35-42 ms Present block is XeSS-generation-bound inside Intel's Present, not backbuffer starvation; extra buffers only queue latency. Default 2 kept | 19.7 (light scene) | ~17 | ~1,770 med | ~39 |
| async presenter spike `LARP_ASYNC_PRESENT=1` (walking smoke, v15) | dedicated present thread behind a depth-2 queue (XeSS only): generation fails intermittently off-thread (20 failures, displayed drops to 21.6, 31 presents >100 ms), no fps gain. Rejected; kept default-off | 15.2 med | ~25 | ~3,420 | 21.6 (broken) |

Run-to-run variance at the spawn scene is large (in-game time of day,
camera micro-position from idle sway, VRAM near-full at ~3,940 MiB):
the same static config measured 14.6, 13.0 and 12.6 fps on good runs
and ~5 fps on runs in a heavier scene state. Cross-run comparisons
below that scale should be read as indicative, not exact.

Final profile: 1280x720 DLSS Quality (sharpening 0.1), XeSS FG 2x, RT
directional/local shadows off, `LARP_DYN_LOD=20,23,0.35,0.75` (density
coupled), `LARP_LAZY_PIPELINES=1` on cold caches,
`LARP_SHARED_COPIES=auto` (breaker-protected), `LARP_THIN_THREADS=4`, `LARP_DLSS_PRESET=L`, explicit stream budget
2000 in the launcher script, reflex boost, texture detail 2 levels down. DRS, shared-owned and the card cap stay opt-in (see round-2 retests).
Native 20 sustained was not reached on this hardware; best settled
native walking medians are ~16–17 fps on v12 (v0.6.1 base), i.e.
~32–34 displayed with XeSS FG. User-reported city driving was ~10 fps
native before the density-coupled governor (v12); that case needs a
human drive to validate. The remaining frame time is mostly title
CPU/waits outside the layer's GPU/prep accounting.

Frame Warp was not testable: it needs `nvngx_latewarp.dll`, which is
not in the install (only `nvngx_dlss.dll`/`nvngx_dlssd.dll`/
`nvngx_dlssg.dll`). Upstream describes it as best in first-person at
high fps without frame generation, so it is not pursued for this
third-person driving case unless the runtime appears.

Operational notes from the night runs:

- The warm manifest identity originally hashed the executable, so any
  fork build silently discarded the warm cache and recompiled ~83k
  listed pipelines at a few per second. Fixed above (legacy fallbacks
  included); never purge the driver DXCache casually — it forces those
  recompiles.
- Cold-cache A/B for the demand burst (`LARP_DEMAND_BURST=0`, warm
  pipeline cache renamed aside) could not be completed through the
  scripted harness: with no manifest the title sat in the menu/loading
  compile queue (~700 pipelines being made, draining ~1.6/s) and the
  fixed-timing pad script never got it in-world. The burst's isolated
  effect remains supported by mechanism (all steady workers + normal
  priority only while a title thread waits) and by the pre-fix cold run
  (1,663 stalls, max 2.4 s) vs post-fix warm runs (≤42, max 524 ms);
  a driving user's first-visit-to-new-area case is between those.
- Synthetic key/mouse input (SendKeys/PostMessage) does not drive the
  title's account-picker screen (it reads raw input); the layer's own
  `LARP_INPUT_SCRIPT` pad script does. Medal's F8 clip hotkey likewise
  ignores synthetic F8 — use a physical keypress to clip.
- A reboot is still pending for the pagefile raise registered earlier
  (initial 12288 / max 24576 MB); commit headroom warnings are expected
  to disappear once it takes effect.

## Build (Windows, NVIDIA)

```powershell
cargo build --release -p larp   # produces target/release/vodka.exe
```

Place the built `vodka.exe` beside the runtime folders of a stock Vodka
install (`D3D12/`, `dlss/`, `streamline/`, `mfg/`, `fsr/`, `SDL3.dll`),
or use the upstream packaging scripts. First start re-translates shaders
once (translator unchanged by this fork, so a warm cache from stock
Vodka carries over).

## Verification

- `cargo test -p larp-gpu --lib`: 375 passed, 14 ignored on the v0.6.1 base (includes new
  tests: `shared_copies_default_on_only_under_6_gib`,
  `compile_throttle_covers_card_headroom`,
  `evictable_only_when_kept_idle_and_solely_owned`,
  `the_executable_is_not_part_of_the_identity`, extended
  `auto_category_target_only_lowers_small_cards_without_an_asked_budget`).
- `cargo test -p larp-hle --lib`: 111 passed, 2 ignored on the v0.6.1 base (includes the
  `dyn_lod` step/nearest-choice tests).
- In-game A/B vs stock Vodka 0.5.5 pending hardware runs: same route,
  compare native fps median/p10, draws, card-memory line, and the
  compile-guard/throttle lines in `play.log`.
