# Whole-modpack benchmark

Minecraft 1.20.1 / Forge. The newest completed and reviewed full-pack comparison below is the 5 October 2026 run with Bons and Furious 1.0.31. It is not a measurement of the current release or the NeoForge port. Earlier runs follow in their own sections with their original hardware and settings.

## 5 October 2026: Bons and Furious 1.0.31

About 9x world-generation throughput, 56% less launch-to-world time and 17% higher average FPS in the matched 64-mob scene, on top of the test pack's existing performance mods. Four measured runs per arm. Server: Core Ultra 9 285K. Client: Ryzen 9 3900X / RTX 3080.

## Results at a glance

| What | Machine | 1.0.31 | 1.0.30 | No Bons | Bons effect |
|---|---|---:|---:|---:|---|
| World generation, 512 chunks (dedicated server) | 285K | 47.6 s | 48.4 s | 435.8 s | **9.2x faster** |
| First 4 chunks outside spawn | 285K | 18.4 s | 18.6 s | 195.6 s | 10.6x faster |
| Server start, launch to "Done" | 285K | 124.6 s | 123.3 s | 141.9 s | -12% |
| Game start-up, launch to world start | 3900X | 153.6 s | 152.5 s | 172.5 s | -11% (19 s) |
| New world, launch to in game | 3900X | 257.1 s | 256.1 s | 588.1 s | **2.3x faster** (5.5 min saved) |
| New world, spawn loading | 3900X | 41.6 s | 41.9 s | 329.4 s | 7.9x faster |
| Flying through new terrain: chunks loaded around you | 3900X | 504 of 529 | 505 | 354 | +42% |
| Same scene, 64 animated mobs: average FPS | 3900X / 3080 | 64.0 | 63.6 | 54.6 | **+17%** |
| Same scene, 64 mobs: 1% low FPS | 3900X / 3080 | 42.1 | 41.1 | 31.4 | +34% |
| Same scene, first minute after joining: average FPS | 3900X / 3080 | 157.0 | 137.0 | 100.4 | +56% (JEI settling, see below) |
| Live server heap after boot | 285K | +30 MiB | +39 MiB | baseline | +1.3% (half is DH buffer noise) |

Every Bons-vs-no-Bons row: 4 runs per arm, all ranges separate, exact permutation p = 0.029 (the smallest possible
with 4 + 4). **1.0.31 vs 1.0.30: no difference in world generation, server start, memory or steady FPS.** 1.0.31's JEI
controls make the game settle 17 s sooner after joining (below), new worlds saved about 5% more Distant Horizons LOD
data, and client start-up was 1-3 s slower (+0.7% in the played cohort, not significant; +1.8%, p 0.029, in the
same-scene cohort), in line with GitHub issue #3. The start-up fix in 1.0.32 is not measured here.

## Design

- **anarchomedia** (Core Ultra 9 285K, 64 GB): dedicated-server cohort, 16 runs = 1.0.31 / 1.0.30 / 1.0.31 with its
  three new controls off / no Bons, 4 each, order ABCD DCBA x2; then single attribution runs (all switches off, no
  terrain switches, no "given back" switches). Fresh world, fixed seed, warm-up of 4 chunks, then 2 x 256 chunks.
- **downstairs** (Ryzen 9 3900X, 32 GB, RTX 3080): singleplayer, 3 arms x 4, order ABC CBA x2. "Played": a fresh world
  with shaders and Distant Horizons, arrival + 90 s flight. "Fixed": one frozen saved world, DH generation off, a static
  overlook (30-60 s after joining) and a scene with 64 animated mobs (68-98 s). 1920x1080, Complementary + Euphoria
  Patches + ACLight, 19 resource packs, 14 GiB heaps, spark at defaults.
- Inherited from benchmark v3: dispenser start-up guard in every client arm, original lake jars, tick-liveness gate,
  identical frozen inputs per worker (both re-hashed after the runs: 39,271 files, 0 changed).
- Numbers compare only within one machine. Nothing here compares with the published 5900X figures.

## Dedicated server (285K)

| Metric | 1.0.31 | 1.0.30 | 1.0.31 new off | No Bons | 1.0.31 vs none |
|---|---:|---:|---:|---:|---:|
| 512 chunks, wall (s) | 47.6 [44.9-48.9] | 48.4 [47.4-48.4] | 47.1 [45.3-48.4] | 435.8 [433.5-438.6] | -89.1% |
| Chunks per second | 10.8 | 10.6 | 10.9 | 1.18 | 9.2x |
| JVM CPU-seconds per chunk | 0.43 | 0.44 | 0.44 | 2.52 | -83% |
| Allocation per chunk (MiB, GC-derived) | 198 | 195 | 205 | 2,026 | -90% |
| First 4 chunks outside spawn (s) | 18.4 | 18.6 | 18.4 | 195.6 | -91% |
| Launch to "Done" (s) | 124.6 | 123.3 | 123.3 | 141.9 | -12% |
| Server "Done (Xs)" world start (s) | 28.2 | 28.0 | 27.9 | 41.2 | -32% |
| Live heap after boot (MiB) | 2,274 | 2,283 | 2,253 | 2,245 | +1.3% |
| Heap without int[] (MiB) | 2,143 | 2,142 | 2,142 | 2,128 | +0.7% |
| Idle CPU, cores | 0.58 | 0.54 | 0.55 | 0.64 | no difference (p 0.6) |

Medians [min-max], n = 4. 1.0.31 vs 1.0.30 and 1.0.31 vs "new off": every difference within run-to-run noise (all
p >= 0.2), as expected for client-only controls; the "new off" arm doubles as a null check of the method.

- **Attribution** (single runs): all switches off 433.0 s, no terrain switches 417.8 s, no "given back" switches 48.9 s.
  The whole generation gain comes from the terrain switches, as in v2 and v3.
- **Heap**: +30 MiB median with Bons, of which int[] +17 MiB (Distant Horizons light-buffer noise, KNOWLEDGE
  2026-10-03). Bons' own caches are about 3 MiB (`TagIds$IdSet` 1.7, `ClimateBoundsShare$Entry` 1.4).
- **World identity** (8 same-arm and 8 cross-arm pairs, decoded block/biome palettes, 552 shared full chunks):
  biomes 100% equal in every pair; equal block sections 92.1-93.9% in same-arm pairs and 92.2-93.9% across arms.
  Cross-arm differences sit inside the run-to-run spread, so there is no sign that Bons changes what is generated.
  (The run-to-run spread itself is the C2ME generation-order race also seen in the 1.0.32 qualification.)

## New world, as played (3900X / 3080)

| Metric | 1.0.31 | 1.0.30 | No Bons | 1.0.31 vs none |
|---|---:|---:|---:|---:|
| Launch to world start (start-up, s) | 153.6 [152.1-154.2] | 152.5 [150.5-153.8] | 172.5 [171.9-173.8] | -11% |
| Launch to in game (s) | 257.1 [255.0-259.1] | 256.1 [255.4-256.7] | 588.1 [585.6-596.3] | -56% |
| Spawn loading, game timer (s) | 41.6 | 41.9 | 329.4 | -87% |
| World start to in game (s) | 103.3 | 103.5 | 415.9 | -75% |
| Seconds until 476 of 529 chunks are loaded on arrival | 2.1 | 2.4 | 3.7 | -42% |
| Flight: mean chunks around the player (of 529) | 504 | 505 | 354 | +42% |
| Flight: share of time with >= 476 chunks loaded | 100% | 100% | 18% | |
| Distant Horizons LOD rows saved | 8,234 | 7,847 | 596 | 13.8x |
| Server tick during arrival / flight (ms) | 12.9 / 11.3 | 13.4 / 11.2 | 19.6 / 15.3 | -34% / -26% |

No FPS is compared here: the arms draw different amounts of terrain. Reproducibility check: benchmark v3 measured the
same machine and pack on 2026-10-04 at 258.1 s (1.0.30) and 595.5 s (no Bons) launch to in game; today 256.1 s and
588.1 s, within about 1%.

## Same scene, FPS (3900X / 3080)

| Metric | 1.0.31 | 1.0.30 | No Bons | 1.0.31 vs none | 1.0.31 vs 1.0.30 |
|---|---:|---:|---:|---:|---:|
| 64 mobs: average FPS | 64.0 [63.0-64.4] | 63.6 [61.6-64.5] | 54.6 [54.1-54.9] | +17% | +0.7% (p 0.54) |
| 64 mobs: 1% low FPS | 42.1 | 41.1 | 31.4 | +34% | +2% (p 0.23) |
| 64 mobs: 99th percentile frame time (ms) | 21.5 | 21.6 | 29.4 | -27% | -0.5% |
| 64 mobs: GPU use | 39% | 39% | 38% | CPU-bound in all arms | |
| 64 mobs: server tick (ms) | 7.3 | 7.4 | 12.3 | -41% | |
| Overlook, first minute: average FPS | 157.0 [156.6-157.4] | 137.0 [136.2-137.7] | 100.4 [99.0-101.9] | +56% | +15% (p 0.029) |
| Overlook, first minute: 1% low FPS | 85.2 | 70.3 | 32.2 | +165% | +21% |
| Overlook, first minute: GPU use | 98% | 84% | 60% | | |
| Overlook after JEI finished: average FPS | 157.0 [156.6-157.4] | 156.7 [156.6-157.3] | 148 (3-4 s window) / 152 (58-60 s) | about +3-6% | 0% |

**Why the overlook numbers need care.** The pack's Bons JEI Deferral mod builds JEI's 124,833 anvil and grindstone
recipes in 2 ms slices per frame after the join. The static overlook (30-60 s after joining) overlaps that work
differently per arm:

| Arm | Deferral finished after join | Its render-thread work | JEI start |
|---|---:|---:|---:|
| 1.0.31 | 27.6 s [26.9-28.9], before the overlook | 4.9 s | 20.2 s |
| 1.0.30 | 44.5 s [43.9-45.5], half the overlook | 9.4 s | 20.1 s |
| No Bons | 56.2 s [55.0-57.6], almost all of it | 10.8 s | 31.6 s |

So the first-minute gaps are real (1.0.31's JEI controls halve that work in game and the game settles 17 s sooner;
Bons as a whole starts JEI 11 s faster), but they are not steady-state FPS. Once the deferral is over, 1.0.31 and
1.0.30 both run the overlook at 157 FPS with the 3080 at 98%: that view is GPU-bound with shaders, so CPU savings cannot
show there. The mob scene (no JEI overlap in any arm, CPU-bound) is the clean FPS comparison: +17% average, +34% 1% lows.

All 12 same-scene runs drew the same frozen world (one tree hash, unchanged after the runs), 64/64 mobs, DH generation
disabled natively, window active 100%, longest server tick gap 0.07 s. Screenshots of every arm match.

## Reliability and limits

All 24 client runs completed without failures. The server cohort required three retries after JVM-internal crashes; failed attempts were retained. The server numbers therefore come from completed runs on a machine with an unresolved stability issue. The optional RTX 4090 client cohort was not used.

The client comparison had the same dispenser-registration startup guard in every arm. No-Bons runs used a test copy of Kismet without its Bons dependency. Other frozen inputs were matched within each machine and checked unchanged after the runs.

C2ME reduceLockRadius was enabled; Distant Horizons used eight generation threads in the new-world tests. These settings and machines differ from the 2 October test, so the two speedup ratios are not a version-to-version improvement measurement. The same-scene FPS test disabled Distant Horizons generation. Only the mob scene was clear of JEI startup work in all arms; the early overlook is not a steady-state FPS result.

No whole-pack measurements of 1.0.33 through 1.0.39 or the NeoForge build are included here. The 1.0.31 build was a qualified private build; 1.0.30 was the public comparison build. This run does not show a significant generation or steady mob-scene FPS gain between those two builds.


## Historical benchmarks: 2 October and 30 September 2026


> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 205-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

## Measured on top of an already optimized modpack

**5.6× faster world generation. 4.8× faster spawn preparation. Previously measured: +10% average FPS with 64 animated mobs and +29% 1% lows in a GPU-bound scene.**

**These gains are ON TOP of the major performance mods already running in the test pack.** Both sides of the comparison keep **ModernFix, FerriteCore, Radium and C2ME**; the client also keeps **Embeddium, ImmediatelyFast and EntityCulling**, along with **Oculus, Distant Horizons, Complementary shaders and Fresh Animations**. The comparison adds or removes Bons and Furious from that existing setup. The figures below separate the 1.0.26 benchmark from the earlier clean FPS test.

### Earlier whole-pack results — 1.0.26, 2 October 2026

Four matched runs per arm, ABBA-ABBA order, same PC and seed; the reference pack had 471 server / 510 client mod JARs at the snapshot. C2ME was enabled on both sides, with `reduceLockRadius=false` throughout this test.

| Workload | With Bons and Furious 1.0.26 | Same stack without Bons | Result |
| --- | ---: | ---: | --- |
| Dedicated server, 512 new chunks | 102 s | 567 s | **5.6× throughput** |
| First 4 chunks of a new world | 23.5 s | 238 s | **90% less time** |
| New singleplayer world, spawn preparation | 58 s | 277 s | **4.8× faster** |
| Game launch to standing in a new world | 242 s | 482 s | **50% less time** |
| CPU time per generated chunk | 0.56 s | 2.91 s | **81% less CPU** |
| Memory allocated per generated chunk | 308 MB | 2,460 MB | **87% less allocation** |
| Distant Horizons LOD records, same 4-minute session | 8,259 | 1,960 | **4.2× as many records built** |

Client start-up before loading a world was 128 vs 136 s (6% faster). Server start-up was unchanged; live heap after server start-up was **70 MB higher** (2.30 vs 2.23 GB). Allocation saved while generating is separate from memory retained. These are whole-modpack results for this PC, pack and seed, not promises for every setup.

### Measured FPS gains — earlier 1.0.21 benchmark, 30 September 2026

The same saved scenes were drawn with the client optimization stack above enabled in both arms, shaders and resource packs on, Distant Horizons generation off, four runs each. These are **measured 1.0.21 results**, retained as historical evidence; they are not a new 1.0.26 FPS measurement.

| Same-scene rendering workload | With Bons 1.0.21 | Same stack without Bons | Result |
| --- | ---: | ---: | --- |
| 64 animated mobs, average FPS | 72.6 | 66.1 | **+10%** |
| 64 animated mobs, 1% low FPS | 40 | 35 | **+16%** (from unrounded data) |
| GPU-bound overlook, 1% low FPS | 89 | 69 | **+29%** |
| GPU-bound overlook, average FPS | 172 | 171 | No significant change |

The 1.0.26 saved-world baseline froze its integrated server in all four runs, while the Bons runs kept 20 TPS. That is documented as a stability result, not used to inflate the FPS comparison. New-world sessions also draw more terrain with Bons, so their frame rates are not a like-for-like comparison.

The individual runs, baseline versions and method follow below.

## Charts

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.26/10-whole-pack-world-generation.png">
  <img alt="Measured 1.0.26 gains on top of the existing performance stack" src="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.26/10-whole-pack-world-generation-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.26/11-whole-pack-same-scene.png">
  <img alt="Historical measured FPS gains from 1.0.21, same client optimization stack" src="https://raw.githubusercontent.com/wiki/BonsUnleashed/bons-and-furious/images/benchmark-1.0.26/11-whole-pack-same-scene-light.png">
</picture>

## Optimization stack retained in both arms

| Mod | Tested version | Where |
|---|---|---|
| ModernFix | 5.27.77 | Client and dedicated server |
| FerriteCore | 6.0.1 | Client and dedicated server |
| Radium Re-Reforged | 0.14.3 | Client and dedicated server |
| C2ME (Forge port) | 0.2.0+alpha.12 | Client and dedicated server |
| Embeddium | 0.3.31+mc1.20.1 | Client |
| ImmediatelyFast | 1.5.5 Forge | Client |
| EntityCulling | 1.10.5 | Client |

The earlier FPS test also retained this client stack. Its dedicated-server generation arm had C2ME off, which is why the old 8.2× generation result and the current 5.6× result must not be compared as if only Bons changed. The newest benchmark uses C2ME on the server too. Other performance and compatibility mods remain part of each pack snapshot; these are the prominent baseline components, not an exhaustive mod list.

The 510 figure is the managed client snapshot count; the client rig's manifest records 508 base JARs before adding back Kismet Gigabyte and the on/absent Bons choice, plus the benchmark probe. The dedicated rig records 471 with Bons and 470 without. The absent arm uses a rig-only Kismet Gigabyte copy differing only in the dependency declaration required to launch without Bons; no code is changed. The same shaders, resource packs, settings and workload are used within each comparison.

[Full historical 1.0.21 benchmark and FPS data](Whole-modpack-benchmark-1.0.21)

## Test hardware

AMD Ryzen 9 5900X, 64 GB RAM, GeForce RTX 3080, Windows 10; Temurin 21.0.12.1, Forge 47.4.16. Client at 1920 × 1080, render distance 11, FPS cap removed.

## Where the world-generation gain comes from (one run each)

| Run (512 chunks) | Switches on | Time |
|---|---:|---:|
| on (median of 4) | 127 of 127 | 101.8 s |
| srv11_nogivenback: the 8 switches that turn other mods' disabled options back on, off | 119 of 127 | 100.8 s |
| srv10_noterrain: only the 3 vanilla terrain switches off | 124 of 127 | 543.2 s |
| absent (median of 4) | mod removed | 567.1 s |
| srv09_off: every switch off | 0 of 127 | 560.9 s |

Same answer as the first benchmark: the generation gain is the three terrain switches (`terrain_density_memo`,
`terrain_final_density_reuse`, `terrain_surface_estimate_share`); every switch off gives no gain; and the 1.0.22/1.0.25
"options given back" switches (Radium/ModernFix/DH/ImmediatelyFast with C2ME) make no difference to this pregen workload.

## The singleplayer freeze without Bons

In the same-scene test both versions load one saved world (1,185 chunks, a 21,852-record Distant Horizons database made
complete beforehand by a 10-minute settle session, DH distant generation off). **In all four runs without Bons the
integrated server stopped ticking 22-25 s after joining** and never recovered before the run ended: ModernFix's watchdog
logged "A single server tick has taken 40001, more than 40000 milliseconds", 0 ticks were recorded in the overlook and
mob phases, and the game took 3-4 minutes to shut down. With Bons the server ran at 20 TPS throughout (600 ticks per
30 s phase, 13 s shutdown).

The watchdog's thread dump shows the server thread stuck in recursively nested chunk waits:
`ServerChunkCache.getChunk` → `managedBlock` → runs another queued task → which is another `getChunk` (submitted from a
non-server thread via `ServerChunkCache$MainThreadExecutor`) → `managedBlock` → ... many levels deep. That is the pattern
of chunk reads from worker threads being routed through the main thread; in this pack the most likely source is
Distant Horizons reading saved chunks while C2ME is installed, which is what 1.0.25's `distanthorizons_c2me_direct_reads`
("keeps Distant Horizons reading saved chunks itself") addresses. **The switch is not proven to be the cause**: no client
attribution run was made. Cheapest proof: one fixed-profile client run with Bons on and only that switch off.

The new-world sessions (fresh world) did not freeze in either version.

## Frame rate: what can and cannot be claimed

- **Same scene (fixed profile):** with Bons the overlook ran 119 vs 115 FPS (+3%, not significant) and the 64-mob scene
  72 vs 67 FPS (+7%, not significant); 1% lows +45% and +55%, frames over 50 ms 0 vs 3. But the version without Bons was
  drawing on top of a frozen server, so this is not a clean rendering comparison; do not quote these as frame-rate gains.
  The first benchmark's clean same-scene result (1.0.21, no freeze): +10% average FPS with 64 mobs, unchanged when
  GPU-bound.
- **New-world sessions:** with Bons far more terrain and 4.2× the Distant Horizons LOD data are loaded and drawn (sprint
  175 vs 259 FPS, overlook 152 vs 175, mob scene 61 vs 68). The two versions draw different scenes; never quote these.
- The integrated-server and start-up numbers above are unaffected by this and stand.

## Same world, faster

Biomes were identical in every compared section of every pair (552 fully generated chunks, 24,288 sections per pair).
Block sections equal: with vs without 91.7% and 91.4%; same version without 91.8% and 91.6%; same version with 92.3% and
90.7% (the world-identity comparisons). The pack's own run-to-run variation grew from about 7% to 8-9% of sections with
C2ME on; the with/without difference is inside it.

## Conditions and caveats

- Pack as of the morning of 2026-10-02: server 471 mods with C2ME, its own Temurin 21.0.12.1 (run.bat), G1 GC log,
  DH server threads 8, spark tickguard.2 at stock settings in both arms;
  client 510 mods with C2ME, the Complementary + Euphoria Patches + ACLight shader pack, Fresh Animations and the other
  active resource packs.
- **C2ME `threadedWorldGen.reduceLockRadius` was false throughout.** A later pack configuration change to true is not part of these measurements.
- One PC, one pack, one seed; 4 runs per arm; the three attribution runs are single runs. The absent arm used the
  rig-only Kismet Gigabyte copy without its bons_and_furious dependency (no EncodedBurst error in any run).
- The session running the harness stayed idle between check-ins; background CPU from other programs was 0.55 vs 0.54
  cores during the pregen windows (equal in both arms).
- Valid-run rules: exit 0, the expected start-up line ("Bons and Furious 1.0.26: 127 of 127" / 0 / 124 / 119 of 127, none
  without the jar), all pregen areas complete, no crash report.

## Per-run values

Server (in run order):

| Run | Arm | Start-up (s) | First 4 chunks (s) | 512 chunks (s) | Chunks/s | CPU-s/chunk | MB/chunk | Live heap (MB) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| srv01_on | on | 121.2 | 24.2 | 102.8 | 4.98 | 0.61 | 299 | 2,296 |
| srv02_absent | absent | 123.3 | 235.3 | 562.9 | 0.91 | 2.86 | 2456 | 2,238 |
| srv03_absent | absent | 123.2 | 241.3 | 569.9 | 0.90 | 2.91 | 2464 | 2,225 |
| srv04_on | on | 116.7 | 22.7 | 102.9 | 4.98 | 0.57 | 324 | 2,276 |
| srv05_on | on | 121.4 | 21.2 | 99.3 | 5.16 | 0.55 | 311 | 2,309 |
| srv06_absent | absent | 122.7 | 244.9 | 580.0 | 0.88 | 2.95 | 2481 | 2,207 |
| srv07_absent | absent | 123.3 | 233.3 | 564.4 | 0.91 | 2.91 | 2432 | 2,234 |
| srv08_on | on | 129.1 | 24.2 | 100.9 | 5.08 | 0.56 | 304 | 2,303 |
| srv09_off | off | 134.4 | 234.8 | 560.9 | 0.91 | 2.89 | 2437 | 2,274 |
| srv10_noterrain | noterrain | 120.9 | 231.8 | 543.2 | 0.94 | 2.60 | 2272 | 2,250 |
| srv11_nogivenback | nogivenback | 120.0 | 21.2 | 100.8 | 5.08 | 0.59 | 304 | 2,243 |

Client, new world as played:

| Run | Arm | Start-up (s) | Spawn area (s) | World start to in game (s) | Sprint chunks mean / fewest | Chunks saved | DH records |
|---|---|---:|---:|---:|---|---:|---:|
| cli01_on | on | 126.5 | 57.9 | 114.8 | 412 / 261 | 1,163 | 7,978 |
| cli02_absent | absent | 137.0 | 266.3 | 335.0 | 310 / 67 | 905 | 1,953 |
| cli03_absent | absent | 135.7 | 282.4 | 350.7 | 313 / 65 | 917 | 1,940 |
| cli04_on | on | 129.5 | 58.0 | 113.7 | 411 / 260 | 1,160 | 8,539 |
| cli05_on | on | 127.4 | 57.7 | 113.0 | 408 / 255 | 1,177 | 7,918 |
| cli06_absent | absent | 139.2 | 271.4 | 338.9 | 315 / 69 | 919 | 2,001 |
| cli07_absent | absent | 135.4 | 286.8 | 355.9 | 311 / 64 | 916 | 1,966 |
| cli08_on | on | 128.8 | 58.1 | 114.3 | 409 / 258 | 1,184 | 9,226 |

Client, saved world (same scene; server ticks in the 30 s overlook phase, 600 = 20 TPS, 0 = frozen):

| Run | Arm | World start to in game (s) | First 30 s FPS | First 30 s TPS | Overlook FPS / 1% low | Mobs FPS / 1% low | Overlook server ticks |
|---|---|---:|---:|---:|---|---|---:|
| fix01_on | on | 54.0 | 66.7 | 20.1 | 120.3 / 53.5 | 72.7 / 41.9 | 600 |
| fix02_absent | absent | 67.1 | 53.0 | 14.2 | 114.6 / 37.7 | 68.4 / 28.6 | 0 |
| fix03_absent | absent | 68.5 | 54.4 | 16.4 | 115.2 / 35.2 | 69.6 / 29.3 | 0 |
| fix04_on | on | 54.8 | 64.0 | 20.2 | 109.6 / 39.8 | 70.7 / 41.5 | 600 |
| fix05_on | on | 54.0 | 65.8 | 20.1 | 118.9 / 54.7 | 67.6 / 37.6 | 601 |
| fix06_absent | absent | 68.2 | 55.5 | 15.4 | 116.0 / 35.2 | 65.7 / 19.5 | 0 |
| fix07_absent | absent | 68.3 | 55.2 | 12.6 | 115.3 / 37.3 | 62.8 / 25.1 | 0 |
| fix08_on | on | 54.1 | 66.8 | 20.2 | 119.3 / 51.4 | 74.3 / 42.2 | 601 |

The tables above retain the individual run values. Machine-readable summaries are in [benchmarks](https://github.com/BonsUnleashed/bons-and-furious/tree/main/benchmarks).

