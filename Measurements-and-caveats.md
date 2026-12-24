# Measurements and caveats

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Every number on this wiki was produced for a specific control, on a specific historical build, in a specific fixture. This page explains what kinds of numbers there are, how they were produced, and the limits of what they show.

## The short version

- **Each figure measures its named workload only**: one method, one phase, one reproduction. "−59.2 %" for Embeddium upload classification is the cost of *that classification step*, not of chunk uploads and not of a frame.
- **Figures are not additive** and do **not** establish a combined FPS or TPS gain. A change that is −90 % on a path costing 0.1 % of a frame saves 0.09 % of the frame.
- **The whole-modpack with/without comparison was last measured on 9 and 10 November 2026**, with Bons and Furious 1.0.49.1, and has its own page, [[Whole-modpack benchmark]]. It is the only aggregate measurement; the control pages make none.
- Several controls are kept although their *timing* was neutral or even slightly worse in a warmed JIT, because they are exact and remove allocation; their pages say so explicitly.

## The kinds of measurement

| Kind | How it was produced | Examples |
|---|---|---|
| **Method benchmark** | The original and the patched method run in the **same Forge JVM** (the installed, Forge-transformed target beside a cloned original with its access flags preserved), ten alternating rounds per side, with `nanoTime` wall time, thread-CPU time and the executing thread's allocation counter. Server fixtures run in a disposable dedicated server with the full 470-mod pack; client fixtures run at the title screen with the pack's resource packs and controlled native objects, with real OpenGL state checked separately. | GeckoLib easing 67.35 → 33.92 ns; Oculus graph reset 166.37 → 16.38 ns |
| **Phase measurement** | The whole phase timed in a real client session over many samples, reported as median / p95 / p99. | AmbientSounds terrain analysis p95 5.4517 → 0.6496 ms; frame-interval difference p95 7.63 → 1.25 ms |
| **Profile share** | The fraction of sampled server-thread or render-thread time attributed to a frame in Spark or Java Flight Recorder, before and after. | Architectury dispatch 4.9–10.5 % → 0.39 %; VS weather 4.25 % → 0 % |
| **Reproduction** | A deterministic replay of a freeze or crash with and without the fix; the result is ticks completed per second and whether it completes at all. | Scuba Gear + Distant Horizons 6.057 → 20 TPS; the 172-chunk C2ME replay completing in 73 s |
| **World A/B** | A throwaway full-pack server world run twice with the same JAR, once with the switches on and once off. | Fowl Play target search 3,394 → 18.8 µs; Scorched tick 8,941 → 739 µs; the 144-chunk generation run of 1.0.18, mean 162 → 75 s |
| **Terrain oracle** | Inside the fixture server, every node or column the patched code reuses or shares is recomputed with vanilla code in the same `NoiseChunk` (or by a differently placed one) and must be the identical object or value; complete noise volumes, base columns and all six heightmaps are compared with the switch on and off. | 1.0.16: 28,285 assertions, Overworld 4,656 reusable nodes always identical; 1.0.18: 1,404 assertions per run, 22 noise dimensions |
| **Whole-modpack A/B** | The same pack run with the mod and with the mod removed, 4 matched runs each in alternating order, same seed and PC; medians with the range of the runs, an exact permutation test. | 1.0.49.1, November 2026: 512 new chunks in 36 s with, 771 s without; 64 animated mobs in the same scene 46.7 FPS with, 37.3 without (see [[Whole-modpack benchmark]]) |

Fixture settings (for the client benchmarks: the pack's JDK 21, ZGC, an 18 GiB heap, a 512 MiB code cache and six exposed processors; for the Valkyrien fixtures: Java 21, G1, four visible processors) are **fixture settings, not recommendations** for your own launcher.

## Noise and how it was handled

The reference machine was shared with other work during most measurements. Sequential runs on it swung by up to ±25 % (Valkyrien sweep 7) or 2× (sweep 6) between launches for unchanged code. Three things make the reported ratios trustworthy anyway:

1. **Same-JVM A/B** arms time the new code and the original algorithm in the same process and compare their ratio across builds.
2. **ABBA / alternating rounds** cancel drift within a launch.
3. **Side-by-side servers** (base and candidate running at the same time, sweep 7) make host load hit both equally.

Where only a single unpaired run exists, the page says so (for example the client standing-probe figure on the Valkyrien page). Where a warmed JIT already eliminated the allocation the patch removes, the page says the saving is interpreter-only or cold-path (Distant Horizons cloud scalars, Oculus shadow edge vectors, Ryoamic Lights entity loop, GeckoLib `RawAnimation.hashCode`).

## Equivalence is checked before speed

Speed was never the first gate. For every control the build tooling and fixtures established, in this order:

1. **Bytecode replay in Forge's own CoreModEngine sandbox**: enabled equals the intended class; disabled equals the untouched class; a never-loaded config still applies (fail-open); a target with a changed opcode or operand in any guarded method comes back untouched without an exception. From 1.0.20 the same cases run through Mixin itself: every mixin config is applied offline to the tested target jars, a control pass with every switch off must apply nothing, and the transformed classes are compared with the originals.
2. **Output oracles**: the original and patched code run on the same inputs (often millions: 8,000,000 GeckoLib float comparisons, 75.4 million Butterflies checks, 1.93 million Valkyrien oracle checks per run, 2,496,115 terrain assertions) and must agree bit-for-bit, including signed zero and NaN where relevant.
3. **Native class dumps**: a dump agent captures every transformed class in a full-pack launch and compares it with the expected class, ignoring only Mixin's per-launch artifacts (handler session tags, merged-lambda prefixes, `@MixinMerged` session ids, generic-signature interface order).
4. **Behaviour checks in real fixtures**: for example 1,010,364 client checks and 3,845 server checks for the 1.0.14 batch, 27,398 dedicated-server assertions for the TaCZ scope, 5 Trackwork models baking with the expected quad counts after a resource reload.

Candidates that passed all of that but regressed in native timing were **withheld**; see the lists at the end of [[Embeddium]] and [[ImmediatelyFast]] and the Valkyrien sweep-4 note on [[Valkyrien Skies]].

## What the published 1.0.15 JAR itself passed

The exact published artifact (SHA-256 `1e8046b5…`) passed:

- the 470-mod full-server regression with the Valkyrien sweep-5, 6 and 7 suites (556.6 s, zero guard skips, no transient fields leaked into saved ship data);
- the focused client initial-load and resource-reload check for the five Trackwork models (43 s, exit 0, no world created);
- 18 adapter guard/equivalence checks for the runtime-read adapters introduced by the public packaging;
- an independent source build whose 47 compiled classes match the staged classes semantically;
- digest checks: the GitHub release asset and the file downloaded back from CurseForge both match the qualified JAR.

These are correctness and regression checks. They are separate from, and do not re-establish, the historical timings quoted on the control pages.

## What the published 1.0.19 JAR itself passed

The exact 1.0.19 artifact (SHA-256 `32b1e645…`, the build of the public source tree, mod id `bons_and_furious`) passed, on 2026-09-29:

- a 471-mod dedicated-server run of the reference pack with a fresh world: the 1.0.15 config file was carried over ("0 of 78 switched off; the old file is kept as `.migrated`"), the start-up summary read "78 of 78 optimizations enabled", no guard skipped, the terrain probe's 1,404 assertions held across 22 noise dimensions (sharing active in 3), 144 chunks were generated with 494,589 of 511,748 surface estimates served from the shared table (96.6 %; three fixture servers shared the machine, so the 92 s wall time of that run is not a measurement), and the terrain helper classes as loaded by the JVM were byte-equal to the JAR's entries;
- a second full-pack server run with the fixture of the two 1.0.19 controls: 2,168 assertions, the six seeded zombified-flower placements produced the same 18 flower blocks (same block-state hash) as the private build, the empty-column placement returned, and a non-offhand `Player.getItemBySlot` call took 7.0 ns against 65.3 ns on the untouched offhand path;
- the 470-mod Valkyrien Skies sweep-5, 6 and 7 regression (542 s, exit 0) with the ship save-data scan (no sweep-7 cache field leaked into `vs_ship_data.dat`, `chunkClaimSet` present);
- the client initial-load and reload check for the five Trackwork models (45 s, exit 0, identical quad counts before and after the reload);
- the technical-name audit of the JAR (file name, mod id, bundled defaults, every guard reading `bons_and_furious.*`, mixin configs, coremod paths, no leftover former spelling);
- an entry-by-entry comparison with the privately qualified build: 184 of 195 entries byte-identical, the other 11 classes (the config loader and the ten terrain helper classes, recompiled from the published source) semantically equal. The two 1.0.19 scripts are shipped as sparse adapters (Spawn and Better Combat are All Rights Reserved): each carries only the added instructions, reads the unchanged instruction bodies from the installed class behind exact fingerprints of every method, and was proven in Forge's own sandbox to produce the same class as the private build (enabled), to leave the class untouched when disabled or when the target differs, and to apply when the configuration was never loaded.

As for 1.0.15, these are correctness and regression checks, separate from the historical timings quoted on the control pages.

## What the published 1.0.21 JAR itself passed

The 1.0.21 artifact (SHA-256 `335632b1…`, the build of the public tree, every patch a mixin) passed, on 2026-09-30:

- every mixin config applied offline, with Mixin itself, to the tested target builds on both sides: no Mixin warning or error, no switch skipped, and a control pass with every switch off that applied nothing;
- a differential proof of the nine new patches on the transformed classes against the installed originals: 37,243,482 comparisons equal (with the NaN-payload note on the Distant Horizons entry);
- a 470-mod dedicated-server run with a fresh world: "84 of 84 optimizations enabled", the config carried over from the former name, the terrain probe's 1,404 assertions across 22 noise dimensions, 144 chunks generated with 95.2 % of surface estimates served from the shared table, no guard skipped, no Mixin problem;
- the 471-mod Valkyrien Skies sweep-5, 6 and 7 regression (474 s, exit 0, ship save data clean) and the Spawn / Better Combat fixture (2,168 assertions, identical flower platform, non-offhand read 5.5 ns) with its control run;
- a 509-mod client session with the pack's shader pack and Distant Horizons: 1,200 ticks, all 84 switches applied, and 18 in-game equivalence checks of the nine new patches against the original code on live objects (439 entity models and 5,800 bone names, 54,657 atlas sprites, 376 block entities, the players' Curios providers for 159 capabilities, 9,146 sampled Distant Horizons buffer events, all 24 Oculus phase labels), all equal.

As for the earlier releases, these are correctness and regression checks, separate from the historical timings quoted on the control pages.

## What the published 1.0.23 JAR itself passed

The 1.0.23 artifact (SHA-256 `4c75c6c0…`, the build of the public tree) passed, on 2026-10-01:

- every mixin config applied offline together with every other mod's mixins and access transformers on the same classes (the `neighbours` check: 36 foreign mixins on the terrain classes, 82 on the vanilla ones, 49 on Forge's, 7 on Oculus'), with Mixin itself, on both sides; two startup crashes found this way (Embeddium's redirect inside the render-layer method, TerraBlender's access transformer on a climate node method) were fixed before the build;
- a differential proof of the eighteen new patches on the transformed classes against the installed originals (the mixed-class tests listed per control);
- a 470-mod client session with the pack's shader pack and Distant Horizons: "107 of 107 optimizations enabled", 121 in-game checks, and 74 digests identical between the run with the eighteen switches on and the run with them off (render layers in five states including a fancy-graphics toggle and a shader reload, all 88,886 translations, column heights and biomes at spawn and 4,800 blocks out in 17 dimensions);
- dedicated-server runs with 512-chunk pregens, switches on, off and off again: probe checks pass, the status ping carries Forge data, biomes identical; block-level differences between on and off (416 chunks) stay within the off/off baseline (423), because this pack's world generation is not block-deterministic between runs, and the three structure starts that differed were reproduced in-process as Structurify's first-come overlap claim, present without this mod;
- the five 1.0.22 switches: their own client and dedicated-server rigs with C2ME on, C2ME off and the switches off (both Radium options restored, 507 chunk lookups identical to the holders' own results, all 1,458 drops through `updateChunkTracking`, HUD batching on), and `rename.py audit`.

As for the earlier releases, these are correctness and regression checks, separate from the historical timings quoted on the control pages.

## Profiles referenced on this wiki

| Reference | What it is |
|---|---|
| Spark `tcY7ssqYNr` (2026-09-09) | server freeze: 93.9 % of 411.6 s in blocking chunk requests (Ice and Fire / Structure Gel lake guards) |
| Spark `k1GLRdISRT` (2026-09-10) | server; VS `postTick` bookkeeping ≈ 3 % of busy time |
| Spark `Xb4orMDfgI` (2026-09-13) | client; VS per-frame entity pass 0.32 % of the render thread |
| September 18 client/server profiles | the accepted normal-play reference for the 1.0.12 and 1.0.14 batches |
| Spark `1ERXo2mTeF` (2026-09-27) | one player on fresh terrain: Occult bed scan parked in chunk generation 152 s of 12.8 min; Fowl Play 8.7 % of the server thread; data-pack functions ≈ 31 % |
| Full-pack JFR, six ships (2026-09-27) | VS share of the server thread 22.8 % → 18.3 % after sweep 6 |

## Reproducing the build

The public repository contains the complete source (every patch a mixin from 1.0.20) and `build.py`, which reproduces the JAR from your own Forge 1.20.1 SRG development classpath and the dependency builds listed in `upstream-credits.json`. The measurement harnesses, disposable fixture worlds and profiles were part of the author's private workspace and are not in the repository; the figures are quoted from the dated reports produced there.


## Published 1.0.26 artifact and 2 October benchmark

SHA-256 `197c939fe6d9d1fa67c05980db327d21eafd371735236ac2b060b57728f78efa`. The exact JAR passed the final client/server confirmations and the 30-run benchmark on 2 October. The 20 controls added since 1.0.23 are documented on their control pages, including in-game differential checks, byte-identical section meshes and recipe-content comparisons. Full-pack world comparisons were assessed against same-version repeats: biomes identical; block variation remained inside the pack's own baseline. The guard builder now replays Forge's field-to-method coremod before fingerprinting.

[[Whole-modpack benchmark]] retains the 1.0.26 generation/start-up results and the earlier 1.0.21 FPS results alongside the newer 5 October comparison. All prominent baseline performance mods remain enabled in both arms. No FPS gain is extrapolated from method timings.

## Published 1.0.30 artifact

SHA-256 `3b32a46648a917e085f7fa8b21c749c869a409444008ddfbe790a10dd02d1a50`. The 121 controls added since 1.0.27 are documented on their control pages with the same kind of evidence as before: each one was compared with the original code on the real classes, with every other installed mod's changes to those classes applied, and then checked in the running game on client and dedicated-server copies of the reference pack, with the switches on and off. Figures marked "public value" come from the offline comparison only, because that code hardly runs in the reference pack.

The 5 October comparison on [[Whole-modpack benchmark]] measured 1.0.30, qualified private build 1.0.31 and the same pack without Bons. Generation and steady mob-scene FPS were similar between the two Bons builds. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.33 artifact

SHA-256 `dbb479dd0151538c904bec668413b3e71ccc989d9caf33522243ecf3eb2a4683`. The five controls added since 1.0.30 are documented on their control pages with the same kind of evidence as before: each one was compared with the original code on the real classes, with every other installed mod's changes to those classes applied, and then checked in the running game on client and dedicated-server copies of the reference pack, with the switches on and off.

The whole-pack benchmark on [[Whole-modpack benchmark]] was last measured with the qualified private 1.0.31 build on 5 October and has not been repeated for 1.0.33. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.34 artifact

SHA-256 `39caa1e5ad4753bde60807318617c2905c3334c1008e63ea948791155f3c4b66`. The control added in 1.0.34 is documented on [[Distant Horizons]] with the same kind of evidence as before: it was compared with the original code on the real classes, with every other installed mod's changes to those classes applied, and then checked in the running game. The changed code of every fix was compared the same way on the real classes, and the release was run on client and dedicated-server copies of the reference pack with the switches on and off.

The whole-pack benchmark on [[Whole-modpack benchmark]] was last measured with the qualified private 1.0.31 build on 5 October and has not been repeated for 1.0.34. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.35 artifact

SHA-256 `a424ab941346ac4709b1664f781739621d3ca83bc2d817aa92a2b6f8860f847d`. The control added in 1.0.35 is documented on [[Minecraft]]. It was measured in the running game: a server of the reference pack with a survival player at midnight, the first 400 ticks after monsters start spawning, the control on and off, on two machines, with and without a profiler attached. The release was also run on client and dedicated-server copies of the reference pack with the switches on and off. Every other control is unchanged from 1.0.34, class for class.

The whole-pack benchmark on [[Whole-modpack benchmark]] was last measured with the qualified private 1.0.31 build on 5 October and has not been repeated for 1.0.35. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.36 artifact

SHA-256 `96ec1b62d1c109cf6e24326ca4f1f50d4ee77d4ed715751bcad204ee17adf88c`. The controls added in 1.0.36 are documented on their mod pages with the same kind of evidence as before: each was compared with the original code on the real classes, with every other installed mod's changes to those classes applied, and then checked in the running game, many of them in a mode that runs the new and the original code side by side and counts differences (about 1.6 billion comparisons on a client and a dedicated server, none different). The release was run on client and dedicated-server copies of the reference pack with the switches on and off.

One whole-server measurement was made for the new world-generation controls: on a dedicated server of the reference pack, pregenerating two areas of 256 chunks took 12.6 and 12.1 s with them and 23.7 and 20.7 s without them (one run each, Core Ultra 9 285K).

The whole-pack benchmark on [[Whole-modpack benchmark]] was last measured with the qualified private 1.0.31 build on 5 October and has not been repeated for 1.0.36. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.38 artifact

SHA-256 `4e78bd0684f99cdbda8cf060e52e00f1196eba07057610f44e677748d5c0cba6`. 1.0.38 adds no controls and changes no measurement. It fixes a start-up crash next to Collections Of Optimizations 4.6 with ElysiumAPI (see [[Known conflicts and workarounds]]). It was run against the published 1.0.36 on client and dedicated-server copies of the reference pack: every control made the same decision, and the dedicated server generated the same terrain.

The whole-pack benchmark on [[Whole-modpack benchmark]] was last measured with the qualified private 1.0.31 build on 5 October and has not been repeated for 1.0.38. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.39 artifact

SHA-256 `7a103877d0e4666af75ad6da4508458c2264beb059c4c1b1c53bf78880128008`. 1.0.39 adds no controls and changes no measurement. It fixes chunk saving next to Bye Pregen (see [[Known conflicts and workarounds]]). It was run against the published 1.0.38 on client and dedicated-server copies of the reference pack: every control made the same decision, and the dedicated server generated the same terrain.

The whole-pack benchmark on [[Whole-modpack benchmark]] was last measured with the qualified private 1.0.31 build on 5 October and has not been repeated for 1.0.39. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## 5 October whole-pack comparison

Four measured runs per arm compared qualified private build 1.0.31, public 1.0.30 and no Bons. The 1.0.31 results include 9.2x world-generation throughput, 56% less launch-to-world time and 17% higher average FPS in the matched 64-mob scene. These are Forge 1.20.1 results, not measurements of the current 1.0.39 or NeoForge releases. [[Whole-modpack benchmark]] records the hardware, matched inputs, three server retries, JEI settling limit and historical results.

## Published 1.0.41 artifact

SHA-256 `6106736007d8ac7811d54e21f7182f7da846ec186c2b136e1504c8e989c42c46`. 1.0.41 includes 1.0.40, which was not published separately. The control 1.0.40 added is documented on [[Valkyrien Skies]]: on a dedicated server with two players on a sailing ship, Valkyrien Skies moved players on the network thread 1,356 times with 1.0.39 and never with 1.0.40. The `frame_pacing` change of 1.0.41 was checked on the title screen of a test client: a key press handled during the limiter's wait was attributed to Bons and Furious by Forge's crash analysis every time with 1.0.40 and never with 1.0.41. Frame times stayed the same, with one limiter call per frame, there and in a world of the reference pack at a 120 FPS cap. Every other control's code is the same as in 1.0.39.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.26 and has not been repeated for 1.0.41. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.42 artifact

SHA-256 `7bf6f24dbfc7813bfadc7b41120270322a66271c5a036bd0d167b6357c9056a6`.

The folded JEI code produced the same 90,260 grindstone recipes in the same order and the same 38,127 anvil recipes; anvil ordering differences were also present between control runs. Ben's Sharks behaviour checks matched stock in all four runs, and 3,900 prey-search checks had no mismatches. The full-pack server comparison matched all 15 terrain digests. These are focused checks, not a new whole-pack benchmark.

## Published 1.0.46 artifact

SHA-256 `8cc718734254b268af8ae4b4a4a96b8760a07aacea5996bb0f0ff37eed84c4a9`. 1.0.46 includes 1.0.44 and 1.0.45. The controls added since 1.0.42 are documented on their mod pages with the same kind of evidence as before: each was compared with the original code on the real classes, with every other installed mod's changes to those classes applied, and then checked in the running game. In a mode that runs the new and the original code side by side, a client of the reference pack made about 4.4 billion such comparisons, none different.

The release ran on client and dedicated-server copies of the reference pack twice: once with Forge 47.4.28, JEI 15.71 and ModernFix 5.27.89, and once with Forge 47.4.16, JEI 15.59 and ModernFix 5.27.77, the builds earlier releases were tested on.

The memory fixes were checked by counting the old worlds each fixed holder keeps after six dimension changes and three reconnects: none with the fixes. In the reference pack, Distant Horizons and Valkyrien Skies keep old worlds through three more holders that this release does not fix yet.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.31 and has not been repeated for 1.0.46. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.47 artifact

SHA-256 `30d93a841fc1f6a688718713254f560785bc5dfc3ccfbfeb080de822efec4083`. 1.0.47 adds one control to 1.0.46, `terrablender_stale_layer_guard`; the other controls are unchanged. The new control was compared with TerraBlender's own code on the real classes of TerraBlender 3.0.1.10 and 3.0.1.11, and run on a dedicated server whose world was opened with VanillaBackport 1.2 and then 1.1.7.10 (its section on [[TerraBlender]] has the figures). The release ran on client and dedicated-server copies of the reference pack with Forge 47.4.28, JEI 15.71 and ModernFix 5.27.89.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.31 and has not been repeated for 1.0.47. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.48 artifact

SHA-256 `d11a4b03889f7f750d4adc3b41d8b16f969c52708907b81e4e9102e7d252eda1`. 1.0.48 adds no controls and changes no measurement. It fixes two crashes next to other mods (see [[Known conflicts and workarounds]]). It ran on client and dedicated-server copies of the reference pack; on the dedicated server every control made the same decision as with the published 1.0.47.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.31 and has not been repeated for 1.0.48. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.48.1 artifact

SHA-256 `09813431facb5526daab7258fb888014cb1de63b9d0c41ef73b1f6ed5261c0c6`. 1.0.48.1 adds no controls and changes no measurement. It fixes a crash at world creation next to another mod (see [[Known conflicts and workarounds]]). It ran on client and dedicated-server copies of the reference pack; on the dedicated server every control made the same decision as with the published 1.0.48.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.31 and has not been repeated for 1.0.48.1. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.49 artifact

SHA-256 `ebae74e636852f44f81658c36d4187eb732e3f79ed731d2ccaaeceeb233385c7`. 1.0.49 adds 501 controls; each is documented on its mod page with the same kind of evidence as before: it was compared with the original code on the real classes, with every other installed mod's changes to those classes applied, and checked in the running game. 189 of them ship switched off: their sections say what they trade or change, and their measurements are for the switch turned on.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.31 and has not been repeated for 1.0.49. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.49.1 artifact

SHA-256 `888b35e254292abeeb6e211bf9bc61ad3cb9918acd0c97bc185f2740761364d5`. 1.0.49.1 adds no controls and changes no measurement. It fixes crashes next to five other performance mods (see [[Known conflicts and workarounds]]). It ran on client and dedicated-server copies of the reference pack; on the dedicated server every control made the same decision as with the published 1.0.49.

The whole-pack benchmark on [[Whole-modpack benchmark]] was repeated with 1.0.49.1 on 9 and 10 November 2026; see the section below. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## 9 and 10 November whole-pack comparison

Four measured runs per arm compared the published 1.0.49.1 at its default settings, the published 1.0.30 and no Bons, with every test on one Ryzen 9 3900X / RTX 3080 PC. 1.0.49.1 generated 512 chunks at 14.1 chunks per second against 0.664 without Bons (21x), reached a new world 59% sooner and ran the matched 64-mob scene at 25% higher average FPS. These are Forge 1.20.1 results, not measurements of the NeoForge build, and they do not compare with the 5 October run, which used a different server PC and an older pack. [[Whole-modpack benchmark]] records the test PC, the design, every arm's results and the limits.

## Published 1.0.49.2 artifact

SHA-256 `a9057858858e22b2f79ec3ab1c084811fac1a48d84803a741f1400af58683ed9`. 1.0.49.2 adds no controls and changes no measurement. It fixes memory kept after leaving a world, crashes next to other mods and error lines in server logs (see [[Version history]] and [[Known conflicts and workarounds]]). It ran on client and dedicated-server copies of the reference pack; on the dedicated server every control made the same decision as with the published 1.0.49.1.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.49.1 on 9 and 10 November 2026 and has not been repeated for 1.0.49.2. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.50 artifact

SHA-256 `3f1742c467fcac027b147480cedb0e5b5d6779bd870c5cdca859c5039e58de70`. 1.0.50 adds nine controls, all switched on by default; each is documented on its mod page. Each one was checked while the game ran, with every answer it changes computed with the original code as well; the world generation controls were also compared on whole worlds (the same biomes everywhere) and the chunk meshing controls on the vertex data of every chunk section. Six give exactly the same results as the original code; three are exact variants whose sections name the one thing that differs. 1.0.50 also fixes crashes next to other mods and wrong behaviour of four older controls (see [[Version history]] and [[Known conflicts and workarounds]]).

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.49.1 on 9 and 10 November 2026 and has not been repeated for 1.0.50. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.0.50.1 artifact

SHA-256 `b98974ac7f6668e84df7192dd8be1cb9943de0ef5ae496070a8ce2884072f6cb`. 1.0.50.1 adds no controls and changes no measurement. It fixes a crash at world load next to Luxium: Let there be light with Embeddium (see [[Known conflicts and workarounds]]). Next to Luxium, and next to any other mod that changes Embeddium's shader loader, `embeddium_shader_source_memo` now steps aside and saves nothing. It ran on client and dedicated-server copies of the reference pack; on the dedicated server every control made the same decision as with the published 1.0.50.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.49.1 on 9 and 10 November 2026 and has not been repeated for 1.0.50.1. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.1.0 artifact

SHA-256 `9b9fef7e58a850dfe88d81d2d1030016982d232a888aec543b8f84f6541c2dbd`. 1.1.0 adds seven controls: five switched on by default and two trade-offs that ship switched off; each is documented on its mod page. Each one was checked while the game ran, wherever possible with every answer it changes computed with the original code as well. Four of the five that ship on give exactly the same results as the original code; one is an exact variant whose section names the one thing that differs, and the two trade-offs say in their sections what they change. 1.1.0 also fixes Chunks Fade In, Structure Essentials' search timeout and Illusion next to this mod, two closed-world leaks and two smaller bugs (see [[Version history]] and [[Known conflicts and workarounds]]).

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.49.1 on 9 and 10 November 2026 and has not been repeated for 1.1.0. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.1.0.1 artifact

SHA-256 `331c81b24ca14ebaed2ad3362a7f43e5664780e54292f53456453eaf2c101756`. 1.1.0.1 adds no controls and changes no measurement. It fixes a crash at start next to ModernFix 5.28.8 and later (see [[Known conflicts and workarounds]]). Next to ModernFix's registry patch, `forge_registry_wrapper_growth` now steps aside and ModernFix's copy of the same change does the work; with ModernFix's BETA features on, `architectury_event_dispatch` and `vanilla_system_report_hardware_reuse` do the same. It ran on client and dedicated-server copies of the reference pack; on the dedicated server every control made the same decision as with the published 1.1.0.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.49.1 on 9 and 10 November 2026 and has not been repeated for 1.1.0.1. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.1.2 artifact

SHA-256 `0ac1d5d3a96790e87c6173ced646c4a2ce04071ae072f8106ac301dfd1005aae`. 1.1.2 adds eight controls, all switched on by default: the six of 1.1.1, which was not published on its own, one for loading block models and one for Scorched Guns. Each is documented on its mod page and was checked while the game ran, with every answer it changes computed with the original code as well wherever that is possible. All of them give the same results as the original code; two differ only in timing, as their sections say: one of the 1.1.1 switches changes the order in which two files can reach the disk, and the Scorched Guns switch leaves out a wait of 0.4 s, so the dodge ends in the same tick as before and only the Scorched Guns timers that count real time see less time pass. 1.1.2 also fixes a crash at world load next to Terbium and smaller compatibility problems (see [[Version history]] and [[Known conflicts and workarounds]]), and the switches were checked against the newest builds of their mods (see [[Compatibility and target versions]]).

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.49.1 on 9 and 10 November 2026 and has not been repeated for 1.1.2. No frame-rate or tick-rate gain is extrapolated from the per-control timings.

## Published 1.1.4 artifact

SHA-256 `ba996445540d0fc49a8605e47ea08871a854340a65cd443ced8df2b2cd68db48`. 1.1.4 adds forty-seven controls, all switched on by default: the twenty of 1.1.3, which was not published on its own, and twenty-seven new ones, two of them fixes. Each is documented on its mod page. Wherever a control gives an answer the original code would give too, the original was worked out alongside while the game ran, and no difference was found. `vanilla_sound_start_no_wait` differs from the original in two cases, which its section describes.

Two things were measured in the whole pack (about 570 mods, a large shader pack). On a Ryzen 9 3900X with an RTX 3080 the game stood still for 1.7 to 2.4 s instead of 9.3 to 13.5 s when a dimension was entered for the first time in a session, once the game had prepared it with this release and as long as the graphics driver knew the shader programs. And with the controls of 1.1.4 for frames, ticks and data packs switched off and on while a single-player world ran, on that computer and on a Core Ultra 9 285K with an RTX 4090, each frame took 4 to 9 % less work and each server tick 4 to 11 % less processor time with them; single results vary by 1 to 3 points. This is work, not frames per second: where the graphics card is the limit, the frame counter does not change.

The whole-pack benchmark on [[Whole-modpack benchmark]] was measured with 1.0.49.1 on 9 and 10 November 2026 and has not been repeated for 1.1.4. No frame-rate or tick-rate gain is extrapolated from the per-control timings.
