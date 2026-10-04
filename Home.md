# Bons and Furious wiki

**Choose your build:** [[Minecraft 1.21.1 NeoForge]] (165 controls; Java 21) or the Forge 1.20.1 documentation below (248 controls). [[NeoForge 1.21.1 control coverage]] explains the differences; [[NeoForge 1.21.1 test results]] records the port checks. All performance figures below are from Forge 1.20.1.

**Bons and Furious** (mod id `bons_and_furious`; 1.0.15 and earlier: `bons_pure_optimizations`) is a Minecraft 1.20.1 Forge mod that patches specific, measured hot spots in vanilla Minecraft, in Forge itself and in 79 optional mods. Every patch is either a *behaviour-preserving optimization* (same answers, less work), a clearly labelled *fix* for a reproduced stall, crash or defect, or one of four documented deliberate changes. Each one has its own switch in `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`), applies only when the exact supported version of its target is installed, and is skipped with a log line otherwise.

This wiki describes **every one of the 248 controls plus the separate Trackwork model repair** in far more detail than the project pages: what the upstream code did, what the patch changes, what is deliberately kept identical, how it was measured, and what to expect when a target is missing or at another version.

| | |
|---|---|
| Current Forge release | **1.0.30** (2026-10-04): [GitHub release](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.0.30) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/bons-and-furious) · [Modrinth](https://modrinth.com/mod/bons-and-furious). 121 controls since 1.0.27 and three crash fixes; see [[Version history]]. |
| Requirements | Minecraft **1.20.1**, Forge **47.3.22 or newer** within 47.x (tested with 47.4.16). No mandatory mod dependencies. |
| Contents | 248 controls: 215 optimizations, 29 fixes and 4 deliberate changes; 2 built-in data-pack function controls and 1 runtime resource repair |
| Targets | Vanilla Minecraft and Forge plus 79 optional mods; see [[Compatibility and target versions]] |
| License | GPL-3.0-only, upstream notices retained; source at [github.com/BonsUnleashed/bons-and-furious](https://github.com/BonsUnleashed/bons-and-furious) |
| Issues | [github.com/BonsUnleashed/bons-and-furious/issues](https://github.com/BonsUnleashed/bons-and-furious/issues) |

## Measured on top of an already optimized modpack

**5.6× faster world generation. 4.8× faster spawn preparation. Previously measured: +10% average FPS with 64 animated mobs and +29% 1% lows in a GPU-bound scene.**

**These gains are ON TOP of the major performance mods already running in the test pack.** Both sides of the comparison keep **ModernFix, FerriteCore, Radium and C2ME**; the client also keeps **Embeddium, ImmediatelyFast and EntityCulling**, along with **Oculus, Distant Horizons, Complementary shaders and Fresh Animations**. The comparison adds or removes Bons and Furious from that existing setup. The figures below separate the latest 1.0.26 benchmark from the earlier clean FPS test.

### Latest whole-pack results — 1.0.26, 2 October 2026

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

Every run, the retained earlier results, the baseline mod versions and the method: [Whole-modpack benchmark](https://github.com/BonsUnleashed/bons-and-furious/wiki/Whole-modpack-benchmark).

## Start here

- [[Installation and configuration]] — installing on client and server, the config file, JVM overrides, upgrading from the retired companion mods.
- [[How the patches are applied]] — mixins and the fingerprint guard that applies or skips every switch whole, the switch plumbing, function packs and the resource repair.
- [[All controls]] — one table with every switch, its target, side, kind and a link to its detailed section.
- [[Measurements and caveats]] — how the numbers on this wiki were produced and what they do and do not claim.
- [[Whole-modpack benchmark]] — the pack run with and without the mod: world generation, new-world loading, the same scene's frame rate and tick time, cost.
- [[Troubleshooting and log messages]] — what each log line means and how to bisect a problem.
- [[Version history]] — what each release added, and why the version stays below 1.1.0.

## The controls, by area

| Page | Controls | Highlights |
|---|---:|---|
| [[Minecraft itself]] | 27 | Terrain preparation: pass-2 reuse (`NoiseChunk` construction −91 % CPU), shared ground-height estimates (95 % of scans skipped), density-graph memo (−59.6 % allocation); 1.0.23: repeated column heights, climate samples and tree searches answered from memory, flat climate bounds, ticking-level memo, fog colour once per frame; keyframe-animation bone lookup without stream pipelines (−92 % per frame); `/data merge` fast path; client frame pacing; 1.0.30: aquifer water-source table, structure terrain blending limited to the pieces in reach (1,209 → 58 ns per block next to a large structure), biome lookups with a bit mask, biome search tree built faster |
| [[Forge]] | 5 | Block render layers remembered per block (122 → 50 ns, with Oculus), server-list ping channel groups (4.2-5.8 → 0.14-0.20 ms), plain translation strings skip the formatter; 1.0.30: server-list status reused while the mod list is unchanged (4.5 → 0.15 ms), object holders updated per registry at start-up |
| [[Structures and world generation]] | 17 | Structurify height-cache retention fix and single-walk settings lookup; seven generation-context fixes that stop Distant Horizons / C2ME generation from freezing or crashing the server, the newest for Spawn's zombified-flower search (1.0.19); 1.0.30: TerraBlender surface rules picked once per biome and built only where used, Oh The Biomes We've Gone and Alex's Caves passes skipped where they cannot apply, Dynamic Trees trunk shapes and a stack-overflow fix |
| [[Valkyrien Skies]] | 15 | Ship chunk bookkeeping −87…94 %, physics terrain conversion −65…69 %, collision-check caching, four ship fixes (terrain snapshot order, NaN back-off, weather occlusion, sculk) |
| [[Trackwork model repair]] | — | Five Trackwork wheel/track models repaired at load time (no switch) |
| [[Radium ModernFix and C2ME]] | 12 | Radium's fast chunk access and player chunk tracking and ModernFix's stronghold cache given back while the C2ME module that would clash with each one is off; Radium's chunk drops routed through vanilla's `updateChunkTracking` so SecurityCraft's camera hook sees them (fix); 1.0.30: Radium's entity-touchable flag once per block class (3.3 µs → 65 ns per state), three Radium fixes (multipart mob collisions, world border listeners, copied palettes), ModernFix model-location walk and cube sharing |
| [[Oculus]] | 12 | Empty shader-graph reset −90 %, vertex conversion −31…34 %, sampler cleanup, buffer affinities, custom uniforms, phase labels built once, Distant Horizons lookup without `Optional`s; 1.0.30: unchanged shadow-pass section searches replayed, outline buffer no longer growing in the shadow pass |
| [[Embeddium and ImmediatelyFast]] | 16 | Upload classification −59 %, lazy job lists, direct upload preparation, serializer lookups without the read lock, layer-prefix comparisons, HUD batching kept on with Call of Yucutan's shader; 1.0.30: unchanged section searches replayed (58-68 % less time per search with a still camera), draw commands reused, translucent quads sorted by packed keys, sprite ticks, idle ImmediatelyFast layers skipped |
| [[Distant Horizons and Ryoamic Lights]] | 18 | Rough-surface generation 3,351 → 494 µs per LOD column, cloud groups sharing per-frame lookups, cloud culling scalars, LOD buffer matrix inverses reused within a pass, ignored-dimension matching, chunk-rebuild loops without boxing, block-entity light checks without the lock; 1.0.30: LOD building and loading (biome memo, pooled names, lock-free reads, sorted faces, air flags), biome blending, biome caches reset between worlds (fix) |
| [[GeckoLib Architectury and Curios]] | 12 | Primitive easing −49.6 %, Architectury dispatch 19×, Curios lookups, lazy modifier maps and a fast path for other mods' capabilities; 1.0.30: GeckoLib bone queues and quad vectors reused, Curios tick skip for entities without slots, tag keys kept, thread-safe caches (fix) |
| [[AmbientSounds and Presence Footsteps]] | 4 | Terrain-scan bound (phase p95 −88 %), biome regex memo, dimension patterns compiled once, footstep duplicate tracking |
| [[EntityCulling ChunkSending and Colorwheel]] | 3 | Occlusion cache cleared only where the last pass wrote (64 → 18 µs, ~100× per second), chunk-packet expiry from a queue, render-phase labels built once |
| [[Mobs animation and AI]] | 17 | Fowl Play flight targets in loaded chunks only, Occult bed scan, Butterflies landing rules, animation dispatch guards, Alex's Caves magnetism, Spawn sea life, Hell Strider, Better Combat offhand lookup, Cryptic Foes sound listeners; 1.0.30: Spawn fly check and sea-life block states |
| [[Magic guns and space]] | 9 | Ars Nouveau perks/mana, TaCZ synced data, Ice and Fire reference lists, Ad Astra gravity; 1.0.30: Ice and Fire tag keys, debug context and model-file lookup |
| [[Entity Texture Features and Entity Model Features]] | 5 | Sprite texture ids worked out once (−95 % per draw), block-entity type strings built once; 1.0.30: EMF cube vertices in one reused vector |
| [[Data pack function fixes]] | 2 | Scorched buried sandcrabs (−92 % script time), Sakes Structures protected check |
| [[Fusion]] | 2 | Connected-texture lookup and render-layer checks with less repeated work |
| [[JEI Farmers Delight and Relics]] | 8 | Recipe decoding 8.8 → 0.4 s; JEI cache indexing; Relics foreign-capability queries; 1.0.30: JEI search index built in the background and list sorted by precomputed keys, Farmer's Delight HUD lookup, Relics fluid-walk check |
| [[Minecraft server and entities]] | 23 | Saved data written by a background writer (server thread 4.9 → 0.9 s for 500 files), packet bursts flushed once, block-entity tickers and chunk holders that remember their state, entity selectors by type, mob searches that skip empty chunk sections, a crash fix for entity searches far out on X |
| [[Create and automation]] | 13 | Create contraption collision boxes in one pass (a 400-block carriage 369 → 1.3 ms), funnel and contraption storage lookups, Pipez filters and network sorting, Storage Drawers labels and count updates, Immersive Engineering earmuff sounds (fix), Cooking for Blockheads compat data (fix) |
| [[Bosses mobs and model libraries]] | 14 | Presence gates for Bosses of Mass Destruction and FD Bosses searches, Alex's Mobs searches, Mowzie's Mobs capability handles, Citadel and Lionfish API model boxes without per-vertex vectors, SlashBlade pose requests, three small fixes |
| [[Libraries recipes and menus]] | 14 | Almost Unified duplicate search without comparing every pair, Kiwi manifests, Placebo, Pehkui, L2 Library, FancyMenu, CIT Reforged item caches, Regions Unexplored fuel lookups, fixes for Nether Expansion and Dungeons Delight |

The three Living Engineering controls of 1.0.19 moved into Living Engineering 3.0.2 itself in 1.0.20; see [[Living Engineering]].

## What this mod is not

- It is **not a claim that the per-patch numbers add up**. Every number on the control pages measures its named method, phase or reproduction on the historical build it was measured on, and results are not additive. The whole-pack effect is a separate measurement with its own page: [[Whole-modpack benchmark]].
- It is **not a replacement for your optimization stack**. Keep Embeddium, ImmediatelyFast, ModernFix, FerriteCore, Radium and C2ME. Bons adds separately implemented changes to paths that still did unnecessary work in the tested pack, including some inside those optimization mods.
- It is **not version-agnostic**. Every patch is bound to the tested target version listed on its page. Other versions are left untouched with one `WARN` line.
