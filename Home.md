# Bons and Furious wiki

**Choose your build:** [[Minecraft 1.21.1 NeoForge]] (260 controls; Java 21) or the Forge 1.20.1 documentation below (384 controls). [[NeoForge 1.21.1 control coverage]] explains the differences; [[NeoForge 1.21.1 test results]] records the port checks. All performance figures below are from Forge 1.20.1.

**Bons and Furious** (mod id `bons_and_furious`; 1.0.15 and earlier: `bons_pure_optimizations`) is a Minecraft 1.20.1 Forge mod that patches specific, measured hot spots in vanilla Minecraft, in Forge itself and in 111 optional mods. Every patch is either a *behaviour-preserving optimization* (same answers, less work), a clearly labelled *fix* for a reproduced stall, crash or defect, or one of five documented deliberate changes. Each one has its own switch in `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`), applies only when the exact supported version of its target is installed, and is skipped with a log line otherwise.

This wiki describes **every one of the 384 controls plus the separate Trackwork model repair** in far more detail than the project pages: what the upstream code did, what the patch changes, what is deliberately kept identical, how it was measured, and what to expect when a target is missing or at another version.

| | |
|---|---|
| Current Forge release | **1.0.47** (2026-10-23): [GitHub release](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.0.47) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/bons-and-furious) · [Modrinth](https://modrinth.com/mod/bons-and-furious). One new control, a fix for worlds whose saved TerraBlender surface rules need a noise that a removed or downgraded mod used to add (every new chunk crashed). See [[Version history]]. |
| Requirements | Minecraft **1.20.1**, Forge **47.3.22 or newer** within 47.x (tested with 47.4.28 and 47.4.16). No mandatory mod dependencies. |
| Contents | 384 controls: 322 optimizations, 57 fixes and 5 deliberate changes; 2 built-in data-pack function controls and 1 runtime resource repair |
| Targets | Vanilla Minecraft and Forge plus 111 optional mods; see [[Compatibility and target versions]] |
| License | GPL-3.0-only, upstream notices retained; source at [github.com/BonsUnleashed/bons-and-furious](https://github.com/BonsUnleashed/bons-and-furious) |
| Issues | [github.com/BonsUnleashed/bons-and-furious/issues](https://github.com/BonsUnleashed/bons-and-furious/issues) |

## Measured on top of an already optimized modpack

Both sides kept **ModernFix, FerriteCore, Radium and C2ME**. The client also kept **Embeddium, ImmediatelyFast and EntityCulling**, plus Oculus, Distant Horizons, Complementary shaders and Fresh Animations. These gains come from adding Bons and Furious to that stack.

**5 October 2026 · Forge 1.20.1 · Bons and Furious 1.0.31 · four measured runs per arm.** Each comparison used the same machine and matched settings, with and without Bons. The server and client results below came from different machines.

| Workload | Without Bons | With Bons 1.0.31 | Result |
| --- | ---: | ---: | --- |
| Generate 512 chunks, dedicated server | 436 s | 48 s | **9.2× throughput** |
| Launch the game and enter a new world | 588 s | 257 s | **56% less waiting** |
| 64 animated mobs, average FPS | 54.6 | 64.0 | **17% higher** |
| Same mob scene, 1% low FPS | 31.4 | 42.1 | **34% higher** |

Server: Core Ultra 9 285K. Client: Ryzen 9 3900X / RTX 3080, 1080p with shaders. C2ME's `reduceLockRadius` was enabled. The FPS test used the same saved world, with Distant Horizons generation off and JEI's background work finished.

Generation also used **83% less CPU time** and approximately **90% less memory allocation per chunk**. That is less temporary garbage, not 90% less RAM: live server heap after startup was about 30 MiB higher with Bons.

Results depend on the pack, settings and hardware. CPU savings may give little extra FPS when the GPU is the limit. This test does not establish how much faster 1.0.31 is than 1.0.26: the machines and settings changed. The same-run 1.0.30 comparison showed similar generation and steady mob-scene FPS.

[Full results, test method and earlier benchmarks](https://github.com/BonsUnleashed/bons-and-furious/wiki/Whole-modpack-benchmark).

## Start here

- [[Installation and configuration]] — installing on client and server, the config file, JVM overrides, upgrading from the retired companion mods.
- [[How the patches are applied]] — mixins and the fingerprint guard that applies or skips every switch whole, the switch plumbing, function packs and the resource repair.
- [[All controls]] — every switch under the mod it patches, with its side, kind and a link to its detailed section.
- [[Compatibility]] — how it gets along with other mods: other optimization mods, the mods it was tested with, known conflicts and the switch that avoids each one.
- [[Redundant mods]] — which other mods Bons and Furious replaces, which it only overlaps and which to keep, including the mods players asked about.
- [[Measurements and caveats]] — how the numbers on this wiki were produced and what they do and do not claim.
- [[Whole-modpack benchmark]] — the pack run with and without the mod: world generation, new-world loading, the same scene's frame rate and tick time, cost.
- [[Troubleshooting and log messages]] — what each log line means and how to bisect a problem.
- [[Version history]] — what each release added, and why the version stays below 1.1.0.

## The controls, by mod

Every control belongs to one target: Minecraft, Forge or one of 110 optional mods. Each target has its own page with all of its controls, and [[All controls]] lists every key under its mod.

| Mod | Controls | Highlights |
|---|---:|---|
| [[Minecraft]] | 80 | Terrain preparation: pass-2 reuse (`NoiseChunk` construction −91 % CPU), shared ground-height estimates (95 % of scans skipped), density-graph memo (−59.6 % allocation); repeated column heights, climate samples and tree searches answered from memory; aquifer water-source table; structure terrain blending limited to the pieces in reach (1,209 → 58 ns per block next to a large structure). Client: frame pacing, keyframe-animation bone lookup without stream pipelines (−92 % per frame), fog colour once per frame. Server: saved data written by a background writer (server thread 4.9 → 0.9 s for 500 files), packet bursts flushed once, block-entity tickers and chunk holders that remember their state, entity selectors by type, mob searches that skip empty chunk sections, a crash fix for entity searches far out on X; 1.0.33: biome lookups outside chunk generation work out their x and z parts once per column; 1.0.35: mob classes prepared on a background thread before their first spawn; 1.0.36: ground-height queries that fill and share only what they need, nearest-structure searches along each ring's border, chunk palettes written directly and chunk codecs reused, data pack selectors by type and tag, inventory changes that test only the advancement conditions that can match (a 36-slot container opening 33.6 → 5.0 ms), two memory fixes; 1.0.44: noise gradients from a lazy table without C2ME; 1.0.45: zipped packs listed from an index (305 → 12 ms for 3,472 listings), resource paths checked without Oculus's per-character hook, block outlines and outlined text reused, idle fire checks skipped (191 → 52 ns per mob), wild animals loaded without an owner exception, level.dat biome lists reused; 1.0.46: biome searches reuse known distances (13 % less per search) |
| [[Forge]] | 10 | Block render layers remembered per block (122 → 50 ns, with Oculus), server-list ping channel groups (4.2-5.8 → 0.14-0.20 ms), plain translation strings skip the formatter, server-list status reused while the mod list is unchanged (4.5 → 0.15 ms), object holders updated per registry at start-up; 1.0.33: mod packets no longer leave direct memory behind on a connected client (fix); 1.0.36: level.dat saves reuse unchanged registry snapshots (95 → 17 ms); 1.0.45: the client's mod resources listed only from the mod files that have a namespace; 1.0.46: registry holder lists grow in powers of two (421 → 12 ms per pass over 41 registries); four controls stand down on Forge 47.4.24 to 47.4.27, which make the same changes |
| [[Distant Horizons]] | 21 | Rough-surface generation 3,351 → 494 µs per LOD column, cloud groups sharing per-frame lookups, cloud culling scalars, LOD buffer matrix inverses reused within a pass, ignored-dimension matching; 1.0.30: LOD building and loading (biome memo, pooled names, lock-free reads, sorted faces, air flags), biome blending, biome caches reset between worlds (fix); 1.0.34: a server reply lost while joining is asked for again (fix); 1.0.36: LOD saving without a lock per byte, tint blending without re-deriving positions; 1.0.46: two fixes that free old worlds after dimension changes |
| [[Valkyrien Skies]] | 18 | Ship chunk bookkeeping −87…94 %, physics terrain conversion −65…69 %, collision-check caching, five ship fixes (terrain snapshot order, NaN back-off, weather occlusion, sculk, player packets on the server thread); 1.0.46: two client fixes, ship block entities unloaded with their chunks and world chunks the server forgets unloaded again |
| [[Embeddium]] | 15 | Upload classification −59 %, lazy job lists, direct upload preparation, serializer lookups without the read lock; 1.0.30: unchanged section searches replayed (58-68 % less time per search with a still camera), draw commands reused, translucent quads sorted by packed keys, sprite ticks; 1.0.36: chunk mesh buffers grow by what they need (fix); 1.0.45: chunk shader sources read once without a shader pack |
| [[Oculus]] | 14 | Empty shader-graph reset −90 %, vertex conversion −31…34 %, sampler cleanup, buffer affinities, custom uniforms, phase labels built once, Distant Horizons lookup without `Optional`s; 1.0.30: unchanged shadow-pass section searches replayed, outline buffer no longer growing in the shadow pass; 1.0.36: entity vertices in the shader layout written in one step, text drawn through Embeddium gets the normal and tangent data of its own quad (fix) |
| [L_Ender's Cataclysm](L-Enders-Cataclysm) | 13 | Capabilities kept on the entity, area attacks and the Monstrous Helm that search only when they can act, leg probes skipped on the server, less work in the Leviathan's rift and the Netherite Monstrosities' block breaking; on the client idle bosses skip their keyframe pass, shield layers reuse the pose just computed, arm-pose events only when a listener can act, item renderers reused, lightning and sound caches that release old worlds (fix); 1.0.45: camera-shake search skipped while nothing shakes; 1.0.46: capability lookups keep the value they found (48 → 23 ns) |
| [[Radium Re-Reforged]] | 8 | Fast chunk access and player chunk tracking given back while the C2ME module that would clash with each one is off; chunk drops routed through vanilla's `updateChunkTracking` so SecurityCraft's camera hook sees them (fix); entity-touchable flag once per block class (3.3 µs → 65 ns per state); three more fixes (multipart mob collisions, world border listeners, copied palettes) |
| [[Curios API]] | 6 | Slot lookups, lazy modifier maps and a fast path for other mods' capabilities; tick skip for entities without slots, tag keys kept, thread-safe caches (fix) |
| [[Ice and Fire]] | 6 | Two generation fixes that stop a server freeze and a generation exception; reference lists, tag keys, debug context and model-file lookup |
| [[GeckoLib]] | 7 | Primitive easing −49.6 %, keyframe selection and animation hashes without temporary objects, bone queues and quad vectors reused; 1.0.45: constant model, texture and animation locations built once, Molang numbers without exceptions |
| [Alex's Caves](Alexs-Caves) | 6 | Magnetism with one point-of-interest query, equipment enumeration without cloning, rare-biome lookup once per column, Teletor generation fix; 1.0.36: item renderers reused; 1.0.45: screen-shake search skipped while no shaking mob exists |
| [Ben's Sharks](Bens-Sharks) | 4 | Unrelated entity callbacks and idle work skipped; repeated prey searches shared; 1.0.44: merged prey search exact from its first tick |
| [[Create]] | 4 | Contraption collision boxes in one pass (a 400-block carriage 369 → 1.3 ms), funnel and contraption storage lookups |
| [[Entity Model Features]] | 8 | Block-entity type strings built once, animation variable lists indexed, model-part lookups remembered, cube vertices in one reused vector; 1.0.36: hand-attachment walk skipped where nothing is attached (1,785 → 424 ns per model pass), animation variables without a new Float, calm mobs leave the anger table (fix); 1.0.45: animation tokens without exceptions (a model load pass 239 → 148 ms) |
| [[JEI]] | 11 | JEI cache indexing; search index built in the background and list sorted by precomputed keys; 1.0.33: brewing recipes found by their ID, tooltip search words read without regex, no synchronization scans on JEI's hidden anvil and grindstone menus; 1.0.42: optional recipe work after joining; 1.0.45 and 1.0.46: three fixes that free old worlds after respawns and dimension changes; recipe deferral works with JEI 15.62 and newer, and two controls stand down there because JEI makes the same changes |
| [[Lionfish API]] | 4 | Model boxes without new vectors per vertex, fluid-walk check without throwaway arrays; 1.0.36: Cataclysm models keep their part lists and found bones, keyframes reuse their maps and transforms |
| [[ModernFix]] | 6 | Stronghold cache given back next to C2ME, model-location walk, cube sharing, creative-tab index; 1.0.45: mod-file caches built ahead in the background; 1.0.46: capability provider guards in its dispatcher (24-27 → 17-18 ns per query); one control stands down on 5.27.89, which makes the same change |
| [[Spawn]] | 5 | Sea life without a `Random` per tick, fly check, waterlogged memo, zombified-flower search fix; 1.0.46: fly capability kept on the entity (37 → 10 ns per lookup) |
| [[TerraBlender]] | 6 | Surface rule picked once per biome, only the surface rules a chunk uses built (since 1.0.45 also with C2ME: 214 → 34 µs per chunk); 1.0.45: stacked copies of its surface rules skipped, and a fix stops level.dat from saving one more copy at every world open; 1.0.46: its biome searches reuse the distances they already know; 1.0.47: a fix skips saved copies of its rules that need a noise no installed mod provides |

**Three controls each (9 mods):** [Alex's Mobs](Alexs-Mobs), [[AmbientSounds]], [[Ars Nouveau]], [[Cryptic Foes]], [Farmer's Delight](Farmers-Delight), [[ImmediatelyFast]], [[Structurify]], [[Subtle Effects]], [[TaCZ]].

**Two controls each (22 mods):** [[Citadel]], [[Dynamic Trees]], [[Entity Texture Features]], [[FD Bosses]], [[Fowl Play]], [[Fusion]], [[Goblins Tyranny]], [[Hostile Villages]], [Jaden's Nether Expansion](Jadens-Nether-Expansion), [[L2 Library]], [[Legendary Monsters]], [[MCreator mods]], [[Mekanism]], [Mowzie's Mobs](Mowzies-Mobs), [[Pipez]], [[Punchy]], [[Relics]], [[Ribbits]], [[Ryoamic Lights]], [[Storage Drawers]], [[Terramity]], [[Unique Dungeons]].

**One control each (61 mods):** [[Ad Astra]], [[Advanced Wall Climber API]], [[Almost Unified]], [[Aquaculture]], [[Architectury API]], [[Artifacts]], [[AzureLib]], [[Better Combat]], [[Bosses of Mass Destruction]], [[Botania]], [[Brutality]], [[Butterflies]], [[Cable Facades]], [[Celestisynth]], [[ChunkSending]], [[CIT Reforged]], [[Clanging Howl]], [[CoFH Core]], [[Colorwheel]], [[Cooking for Blockheads]], [[Critters and Companions]], [[Cucumber]], [[Dungeons Delight]], [[ElysiumAPI]], [[EntityCulling]], [[FancyMenu]], [[Flywheel]], [[Immersive Aircraft]], [[Immersive Engineering]], [[Item Filters]], [[Kiwi]], [[Knight Lib]], [[L2 Hostility]], [[LDLib]], [[More Artifacts]], [[Mutant Monsters]], [Nature's Aura](Natures-Aura), [[Nether Depths Upgrade]], [[Occult]], [Oh The Biomes We've Gone](Oh-The-Biomes-Weve-Gone), [[Particular]], [[Pehkui]], [[Placebo]], [[Presence Footsteps]], [[Rats]], [[Regions Unexplored]], [[Reliquary]], [Sake's Structures](Sakes-Structures), [[Scorched]], [[Scuba Gear]], [[Simply Swords]], [SlashBlade: Resharped](SlashBlade-Resharped), [Slice & Dice](Slice-and-Dice), [[Smart Particles]], [[Species]], [[Structure Gel API]], [[Text Animator]], [[TreeChop]], [[Under the Moon]], [[XercaPaint]], [[Zeta]].

**Without a switch:** [[Trackwork model repair]] (five Trackwork wheel and track models repaired at load time).

The three Living Engineering controls of 1.0.19 moved into Living Engineering 3.0.2 itself in 1.0.20; see [[Living Engineering]].

## What this mod is not

- It is **not a claim that the per-patch numbers add up**. Every number on the control pages measures its named method, phase or reproduction on the historical build it was measured on, and results are not additive. The whole-pack effect is a separate measurement with its own page: [[Whole-modpack benchmark]].
- It is **not a replacement for your optimization stack**. Keep Embeddium, ImmediatelyFast, ModernFix, FerriteCore, Radium and C2ME. Bons adds separately implemented changes to paths that still did unnecessary work in the tested pack, including some inside those optimization mods.
- It is **not version-agnostic**. Every patch is bound to the tested target version listed on its page. Other versions are left untouched with one `WARN` line.
