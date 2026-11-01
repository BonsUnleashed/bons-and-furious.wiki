# Compatibility and target versions

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Bons and Furious 1.0.48.1 targets vanilla Minecraft 1.20.1, Forge 47.4.28 itself (and 47.4.16), and the **111 optional mods** below, at the exact builds they were developed and tested against. Nothing is mandatory: a missing target is simply never patched, and a target at a different build is left untouched with one `WARN` line per class (see [[How the patches are applied]]).

This page lists the mods Bons and Furious patches. How it gets along with other mods is on [[Compatibility]], the mods it was tested with on [[Tested mod list]], and the known conflicts on [[Known conflicts and workarounds]].

## Target table

| Mod (mod id) | Tested build | Side | Controls | Upstream license (as recorded) |
|---|---|---|---:|---|
| [Minecraft](Minecraft) (`minecraft`) | 1.20.1 | BOTH / CLIENT / SERVER | 80 | — |
| [Forge](Forge) (`forge`) | 47.4.28 (47.4.16 too) | BOTH / CLIENT | 10 | LGPL-2.1 |
| [Ad Astra](Ad-Astra) (`ad_astra`) | 1.15.20 | BOTH | 1 | Terrarium License |
| [Alex's Caves](Alexs-Caves) (`alexscaves`) | 2.0.2 | BOTH / CLIENT / SERVER | 6 | LGPL |
| [AmbientSounds](AmbientSounds) (`ambientsounds`) | 6.3.8 | CLIENT | 3 | LGPL-3.0-only |
| [Architectury API](Architectury-API) (`architectury`) | 9.2.14 | BOTH | 1 | LGPL-3.0 |
| [Ars Nouveau](Ars-Nouveau) (`ars_nouveau`) | 4.12.7 | BOTH | 3 | GPL |
| [Better Combat](Better-Combat) (`bettercombat`) | 1.8.6+1.20.1 (Forge) | BOTH | 1 | All Rights Reserved (repository LICENSE; the mods.toml says GPL-3.0) |
| [Butterflies](Butterflies) (`butterflies`) | 7.10.9 | BOTH | 1 | All Rights Reserved |
| C2ME (`c2me`), read only | 0.2.0+alpha.12 (`c2meF`) | BOTH | companion of the Radium and ModernFix restores; nothing of C2ME is patched | MIT |
| [ChunkSending](ChunkSending) (`chunksending`) | 3.7 | BOTH | 1 | All Rights Reserved |
| [Colorwheel](Colorwheel) (`colorwheel`) | 1.3.0+mc1.20.1 | CLIENT | 1 | LGPL-3.0 |
| [Cryptic Foes](Cryptic-Foes) (`crypticfoes`) | 1.0.4 | BOTH / CLIENT | 3 | All Rights Reserved |
| [Curios API](Curios-API) (`curios`) | 5.14.1+1.20.1 | BOTH | 6 | LGPL-3.0-or-later |
| [Distant Horizons](Distant-Horizons) (`distanthorizons`) | 3.3.2 | BOTH / CLIENT | 21 | LGPL |
| [Embeddium](Embeddium) (`embeddium`) | 0.3.31+mc1.20.1 | CLIENT | 15 | LGPL-3.0-only |
| [Entity Model Features](Entity-Model-Features) (`entity_model_features`) | 3.2.4 | CLIENT | 8 | LGPL-3.0 |
| [Entity Texture Features](Entity-Texture-Features) (`entity_texture_features`) | 7.1 | CLIENT | 2 | LGPL-3.0 |
| [EntityCulling](EntityCulling) (`entityculling`) | 1.10.5 | CLIENT | 1 | tr7zw Protective License; the patched classes are the bundled OcclusionCulling library (MIT) |
| [Fowl Play](Fowl-Play) (`fowlplay`) | 1.1.2+1.20.1-forge | BOTH | 2 | MIT |
| [GeckoLib](GeckoLib) (`geckolib`) | 4.8.4 | BOTH / CLIENT | 7 | MIT |
| [Goblins Tyranny](Goblins-Tyranny) (`goblins_tyranny`) | 1.2.3-forge-1.20.1 | BOTH | 2 | All Rights Reserved |
| [Hostile Villages](Hostile-Villages) (`hostilevillages`) | 1.20.1-5.7 | BOTH | 2 | All rights reserved |
| [Ice and Fire](Ice-and-Fire) (`iceandfire`) | 2.1.13-1.20.1-beta-5 | BOTH / CLIENT | 6 | LGPL |
| [ImmediatelyFast](ImmediatelyFast) (`immediatelyfast`) | 1.5.5 (Forge, `+1.20.4` build) | CLIENT | 3 | LGPL-3.0-or-later |
| [ModernFix](ModernFix) (`modernfix`) | 5.27.77 and 5.27.89 | BOTH / CLIENT | 6 | LGPL-3.0 |
| [Nether Depths Upgrade](Nether-Depths-Upgrade) (`netherdepthsupgrade`) | 3.1.5-1.20 | BOTH | 1 | MIT |
| [Occult](Occult) (`occult`) | 1.0.0 Alpha 5 | BOTH | 1 | MIT |
| [Oculus](Oculus) (`oculus`) | 1.8.0 | CLIENT | 14 | LGPL-3.0-only |
| [Presence Footsteps](Presence-Footsteps) (`presencefootsteps`) | 1.20.1-1.9.1-beta.1 | CLIENT | 1 | MIT |
| [Radium Re-Reforged](Radium-Re-Reforged) (`radium`) | 0.14.3 | BOTH | 8 | LGPL-3.0-only |
| [Ryoamic Lights](Ryoamic-Lights) (`ryoamiclights`) | 0.2.3+mc1.20.1 | CLIENT | 2 | MIT |
| [Sake's Structures](Sakes-Structures) (`sakes_structures`) | 0.2.1-forge-1.20.1 | BOTH | 1 | MIT |
| [Scorched](Scorched) (`mr_scorched`) | 1.1.3e | BOTH | 1 | custom terms |
| [Scuba Gear](Scuba-Gear) (`scuba_gear`) | 1.20.1-1.0.6 | BOTH | 1 | Modding Legacy Lesser Terms |
| [Spawn](Spawn) (`spawn`) | 4.0.7-1.20.1 | BOTH | 5 | All Rights Reserved |
| [Structure Gel API](Structure-Gel-API) (`structure_gel`) | 1.20.1-2.16.2 | BOTH | 1 | GPL-3.0 |
| [Structurify](Structurify) (`structurify`) | 2.0.34+mc1.20.1 | BOTH | 3 | CC BY-NC-ND 4.0 |
| [Timeless and Classics Zero](TaCZ) (`tacz`) | 1.20.1-1.1.5 | BOTH / CLIENT | 3 | GPL-3.0 / CC BY-NC-ND 4.0 |
| [Terramity](Terramity) (`terramity`) | 0.9.8-forge-1.20.1 | BOTH / CLIENT | 2 | All Rights Reserved |
| [Trackwork](Trackwork-model-repair) (`trackwork`) | 1.20.1-1.2.3 | CLIENT | repair only | MIT code, all-rights-reserved assets |
| [Under the Moon](Under-the-Moon) (`underthemoon`) | 1.0.5 | BOTH | 1 | not recorded |
| [Valkyrien Skies](Valkyrien-Skies) (`valkyrienskies`) | 2.4.11 (`valkyrienskies-120-2.4.11`) | BOTH / CLIENT | 18 | Apache-2.0 |
| [Farmer's Delight](Farmers-Delight) (`farmersdelight`) | 1.20.1-1.3.4 | BOTH / CLIENT / SERVER | 3 | MIT |
| [Fusion](Fusion) (`fusion`) | 1.3.14+a | CLIENT | 2 | All Rights Reserved; only our own injection/helper code and record-hash memo are distributed |
| [JEI](JEI) (`jei`) | 15.59.0.212 (15.71.0.224 for the controls that name it) | CLIENT | 11 | MIT |
| [Relics](Relics) (`relics`) | 0.8.0.13 | BOTH | 2 | All Rights Reserved; our own early-return injection only |
| [Alex's Mobs](Alexs-Mobs) (`alexsmobs`) | 1.22.9 | BOTH / CLIENT | 3 | LGPL |
| [Almost Unified](Almost-Unified) (`almostunified`) | 0.11.0 | BOTH | 1 | LGPL-3.0 |
| [Artifacts](Artifacts) (`artifacts`) | 9.5.16 | BOTH | 1 | MIT |
| [Bosses of Mass Destruction](Bosses-of-Mass-Destruction) (`bosses_of_mass_destruction`) | 1.1.2 | BOTH | 1 | LGPL |
| [CIT Reforged](CIT-Reforged) (`citreforged`) | 1.0.2 | BOTH | 1 | MIT |
| [Citadel](Citadel) (`citadel`) | 2.6.1 | CLIENT | 2 | LGPL |
| [CoFH Core](CoFH-Core) (`cofh_core`) | 11.0.2 | CLIENT | 1 | CoFH "Don't Be A Jerk" license |
| [Cooking for Blockheads](Cooking-for-Blockheads) (`cookingforblockheads`) | 16.0.15 (Minecraft 1.20.1) | BOTH | 1 | All Rights Reserved |
| [Create](Create) (`create`) | 6.0.8 | BOTH | 4 | MIT |
| [Critters and Companions](Critters-and-Companions) (`crittersandcompanions`) | 2.3.5 (Minecraft 1.20.1) | BOTH | 1 | MIT |
| [Cucumber](Cucumber) (`cucumber`) | 7.0.16 | BOTH | 1 | MIT |
| [Dungeons Delight](Dungeons-Delight) (`dungeonsdelight`) | 1.2.10 | BOTH | 1 | AZURUNE License |
| [Dynamic Trees](Dynamic-Trees) (`dynamictrees`) | 1.20.1-1.4.11 | BOTH | 2 | MIT |
| [FancyMenu](FancyMenu) (`fancymenu`) | 3.9.14 | CLIENT | 1 | DSMSL v3.1 |
| [FD Bosses](FD-Bosses) (`fdbosses`) | 3.1.0.3 (Minecraft 1.20.1) | BOTH / CLIENT | 2 | All Rights Reserved |
| [Immersive Engineering](Immersive-Engineering) (`immersiveengineering`) | 10.2.0-183 | CLIENT | 1 | Blu's License of Common Sense |
| [Jaden's Nether Expansion](Jadens-Nether-Expansion) (`netherexp`) | 2.3.5 | BOTH / CLIENT | 2 | CC BY-NC-SA 4.0 |
| [Kiwi](Kiwi) (`kiwi`) | 11.8.28 | BOTH | 1 | MIT |
| [L2 Library](L2-Library) (`l2library`) | 2.5.1-slim (inside Ars Delight 1.2.2); 2.5.1 (inside Ars Delight 1.2.2) | BOTH / CLIENT | 2 | LGPL-2.1 |
| [Legendary Monsters](Legendary-Monsters) (`legendary_monsters`) | 2.2.2 | CLIENT | 2 | All Rights Reserved |
| [Lionfish API](Lionfish-API) (`lionfishapi`) | 2.8 (3.0 has the same check); 3.0 (L_Ender's Cataclysm) | BOTH / CLIENT | 4 | LGPL |
| [Mowzie's Mobs](Mowzies-Mobs) (`mowziesmobs`) | 1.7.3 | BOTH / CLIENT | 2 | custom terms |
| [Mutant Monsters](Mutant-Monsters) (`mutantmonsters`) | 8.0.7 | BOTH | 1 | AGPL-3.0-or-later |
| [Oh The Biomes We've Gone](Oh-The-Biomes-Weve-Gone) (`biomeswevegone`) | 1.8.0 | SERVER | 1 | All Rights Reserved |
| [Particular](Particular) (`particular`) | 1.2.7 | CLIENT | 1 | MIT |
| [Pehkui](Pehkui) (`pehkui`) | 3.8.2 | BOTH | 1 | MIT |
| [Pipez](Pipez) (`pipez`) | 1.20.1-1.2.26 | BOTH | 2 | All Rights Reserved |
| [Placebo](Placebo) (`placebo`) | 8.6.3 | BOTH | 1 | MIT |
| [Regions Unexplored](Regions-Unexplored) (`regions_unexplored`) | 0.5.6+1.20.1 | BOTH | 1 | All Rights Reserved |
| [Ribbits](Ribbits) (`ribbits`) | 3.0.2 | BOTH / SERVER | 2 | LGPL-3.0 |
| [Simply Swords](Simply-Swords) (`simplyswords`) | 1.56.0-1.20.1 | BOTH | 1 | Timefall Development License |
| [SlashBlade: Resharped](SlashBlade-Resharped) (`slashblade`) | 1.9.65 | CLIENT | 1 | MIT (art: All Rights Reserved) |
| [Slice & Dice](Slice-and-Dice) (`sliceanddice`) | 3.6.0 | BOTH | 1 | see the project's LICENSE.txt |
| [Storage Drawers](Storage-Drawers) (`storagedrawers`) | 12.15.1; 1.20.1-12.15.1 | BOTH / CLIENT | 2 | MIT |
| [TerraBlender](TerraBlender) (`terrablender`) | 3.0.1.10 | BOTH / SERVER | 6 | LGPL-3.0 |
| [Aquaculture](Aquaculture) (`aquaculture`) | 2.5.5 | CLIENT | 1 | All Rights Reserved |
| [ElysiumAPI](ElysiumAPI) (`elysium_api`) | 1.1.3 | BOTH | 1 | LGPL |
| [L_Ender's Cataclysm](L-Enders-Cataclysm) (`cataclysm`) | 3.16 | BOTH / CLIENT / SERVER | 13 | CC BY-NC-ND 4.0 |
| [Mekanism](Mekanism) (`mekanism`) | 1.20.1-10.4.13.69 | BOTH | 2 | MIT |
| [Rats](Rats) (`rats`) | 1.20.1-8.1.3 | CLIENT | 1 | LGPL |
| [XercaPaint](XercaPaint) (`xercapaint`) | 1.20.1-1.0.1 | CLIENT | 1 | GPL-3.0 |
| [Ben's Sharks](Bens-Sharks) (`benssharks`) | 1.3.0 | BOTH | 4 | LGPL-3.0 |
| [Advanced Wall Climber API](Advanced-Wall-Climber-API) (`awcapi`) | 1.0.3 (inside Nyf's Spiders 3.0.2) | BOTH | 1 | All Rights Reserved |
| [AzureLib](AzureLib) (`azurelib`) | 3.0.13 | CLIENT | 1 | MIT |
| [Botania](Botania) (`botania`) | 1.20.1-456 | BOTH | 1 | Botania License |
| [Brutality](Brutality) (`brutality`) | 0.8.4 | CLIENT | 1 | MIT |
| [Cable Facades](Cable-Facades) (`cable_facades`) | 2.1.3 | BOTH | 1 | All Rights Reserved |
| [Celestisynth](Celestisynth) (`celestisynth`) | 1.3.4 | CLIENT | 1 | MIT |
| [Clanging Howl](Clanging-Howl) (`clanginghowl`) | 1.0.4 | BOTH | 1 | All Rights Reserved |
| [Flywheel](Flywheel) (`flywheel`) | 1.0.5 (inside Create 6.0.8) | CLIENT | 1 | MIT |
| [Immersive Aircraft](Immersive-Aircraft) (`immersive_aircraft`) | 1.1.8 | BOTH | 1 | GPL-3.0-only |
| [Item Filters](Item-Filters) (`itemfilters`) | 2001.1.0-build.53 | BOTH | 1 | LGPL-3.0 |
| [Knight Lib](Knight-Lib) (`knightlib`) | 2.0.3 | CLIENT | 1 | LGPL-3.0 |
| [L2 Hostility](L2-Hostility) (`l2hostility`) | 2.5.19 | BOTH | 1 | All Rights Reserved |
| [LDLib](LDLib) (`ldlib`) | 1.0.52.a | CLIENT | 1 | GPL-3.0 |
| [MCreator mods](MCreator-mods) (`mcreator`) | Born in Chaos 1.7.5, Luminous Beasts 1.2.3, Rustic Engineer 1.1.2, Terramity 0.9.8, Under the Moon 1.0.5 | BOTH | 2 | All Rights Reserved (Born in Chaos, Terramity), Apache-2.0 (Luminous Beasts), not stated (Rustic Engineer, Under the Moon) |
| [More Artifacts](More-Artifacts) (`moreartifacts`) | 1.5.5 | BOTH | 1 | All Rights Reserved |
| [Nature's Aura](Natures-Aura) (`naturesaura`) | 39.4 | SERVER | 1 | MIT |
| [Punchy](Punchy) (`punchy`) | 2.8g | CLIENT | 2 | All Rights Reserved |
| [Reliquary](Reliquary) (`reliquary`) | 2.0.45 | SERVER | 1 | GPL-3.0 |
| [Smart Particles](Smart-Particles) (`smart_particles`) | 20.1.10 | CLIENT | 1 | MIT |
| [Species](Species) (`species`) | 3.5 | CLIENT | 1 | All Rights Reserved |
| [Subtle Effects](Subtle-Effects) (`subtle_effects`) | 1.15.1-hotfix.1 | CLIENT | 3 | All Rights Reserved |
| [Text Animator](Text-Animator) (`textanimator`) | 2.5.4 | BOTH | 1 | Apache-2.0 |
| [TreeChop](TreeChop) (`treechop`) | 0.19.0 | SERVER | 1 | MIT |
| [Unique Dungeons](Unique-Dungeons) (`uniquedungeons`) | 0.70.3.2 | BOTH / CLIENT | 2 | MIT |
| [Zeta](Zeta) (`zeta`) | 1.0-24 (with Quark 4.0-460) | BOTH | 1 | CC BY-NC-SA 3.0 (see the project's LICENSE.md) |

The exact JAR file names and SHA-256 digests of the tested builds are in [`upstream-credits.json`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/upstream-credits.json). The reference pack's Spawn 4.0.7 build carried a local, data-only change; the patched classes are the stock ones. Better Combat, added as a target in 1.0.19, is the one target without an entry in `mods.toml`: its mixin targets one of Better Combat's own Mixin classes and needs no load ordering, and the guard still skips it on any other build.

## Other versions of a target

The guard compares **bytecode**, not version strings. In practice:

- A newer build of a target whose patched methods are unchanged still receives the patch.
- Since 1.0.46, a control whose change a newer build of its target now makes itself stands down on that build with one `INFO` line (`fixed upstream in <mod> <version>, stands down`) and keeps working on the older builds. Eight do this on Forge 47.4.24 to 47.4.27, JEI 15.62 and ModernFix 5.27.89. Two controls accept two builds of their target: `forge_status_ping_memo` (Forge 47.4.16 and 47.4.28) and `jei_join_recipe_deferral` (JEI 15.59 and 15.71).
- A build whose patched methods differ is skipped, with `WARN … skipped for <class> because the installed class does not match the supported version`. The rest of that mod, and every other control, are unaffected.
- For the two data-pack function fixes the comparison is a SHA-256 of the original function files; a changed Scorched or Sakes Structures keeps its own functions.
- For the Trackwork repair the comparison is a SHA-256 of each model file; a changed model is served unmodified.

The guards are intended to leave changed targets untouched. They reduce compatibility risk; they do not guarantee compatibility with every combination of other mods. If a target update produces a skip line, that control is inactive until a Bons build supports it.

## Loader and game versions

| | Supported |
|---|---|
| Minecraft | 1.20.1 only |
| Forge | 47.3.22 and newer within 47.x; tested 47.4.28 and 47.4.16 |
| NeoForge, Fabric, Quilt | not supported |
| Other Minecraft versions | not supported (the mod's `mods.toml` refuses to load) |

## Living alongside other performance and compatibility mods

The reference pack that every measurement comes from runs Embeddium, ImmediatelyFast, ModernFix, FerriteCore, Radium, C2ME, Distant Horizons, Oculus, Entity Texture Features, Embedded Block Entities, Better Combat and Vivecraft. Specific interactions that were checked:

- **ModernFix**: its density-function wrapper cache is left intact by `terrain_density_memo`, which memoises at a different layer. The two 1.0.16/1.0.18 terrain controls were qualified in the same pack with ModernFix, C2ME and every other mod present; other mods' density functions and the Nether's y-reading `cache_2d` are exactly the cases they leave to vanilla code.
- **Entity Texture Features**: injects into Oculus' `getBuffer`; `oculus_primitive_buffer_affinities` preserves those hooks, and the production method with them passes separate output tests. Since 1.0.21 ETF is a target itself: `etf_sprite_texture_id_memo` replaces ETF's own hook on `Material.buffer` with an equal one that remembers each sprite's texture id (MixinSquared cancels the original only while the switch applies; another ETF build keeps its own).
- **Embedded Block Entities, Oculus, Valkyrien Skies** all modify Embeddium's `RenderSectionManager`; the Embeddium controls preserve those call sites, and the native transformed class was audited.
- **C2ME**: two generation-context fixes exist specifically because C2ME's `CheckedThreadLocalRandom` exposes mods that read the live world's random from a worker thread.
- **Distant Horizons**: six generation-context fixes exist because content mods reach into the live world from DH's generation regions; DH itself now has seven controls covering rendering, generation, configuration and C2ME integration (the rough-surface density copy is only used after 256 probes of the copy and the original agree).
- **Radium**: its hash palettes were included in the Valkyrien terrain-conversion oracles. Since 1.0.22 Radium is a target itself: two of its options are given back while the C2ME module that replaces each one is off, and its chunk drops go through vanilla's `updateChunkTracking` (see [[Radium Re-Reforged]]). Radium's `mixin.ai.poi` stays off (Valkyrien Skies forces it off; the two cannot coexist), and so does `mixin.block.moving_block_shapes` (Supplementaries' sliding blocks).
- **ModernFix (C2ME)**: `mixin.perf.cache_strongholds` is given back with exactly C2ME 0.2.0+alpha.12; `release_protochunks`, `paper_chunk_patches` and `chunk_deadlock` stay off because C2ME modules that are on here really overlap them.
- **C2ME**: not patched. The restores read C2ME's own module entry points to see whether a module is on; the pack's C2ME profile itself is unchanged.
- **Better Combat, Vivecraft**: their equipment hooks are in the Hell Strider fixture; custom player subclasses keep the original double read.
- **Collections Of Optimizations** (tested 4.4; 4.6 checked since 1.0.36; 4.7 to 5.1 since 1.0.45): 103 controls make the same change as one of its options (four since 1.0.27: frame pacing, Architectury event dispatch, GeckoLib easing, the Alex's Caves magnet query; twenty more since 1.0.30; twenty-eight more since 1.0.36 for its version 4.6, fourteen of them new controls; fifty-one more since 1.0.45 for its versions 4.7 to 5.1, thirty-one of them new controls). Exactly one copy of each runs: while COO's option for it is on, the Bons control steps aside; while it is off, the Bons control applies and leaves COO's mixin out. One log line per control says which. With 1.0.26 and earlier, COO 4.4 plus Alex's Caves crashed on the first magnetism tick. Run together again with 1.0.34 on 6 October 2026: generated terrain was identical with and without Bons and Furious. The 1.0.36 rules for its version 4.6 were checked on the game's classes with its 4.6 changes applied, and in 1.0.38 also in a running game with ElysiumAPI (on a client and a dedicated server; the server generated the same terrain as without Bons and Furious); with 1.0.35, fourteen older controls and COO 4.6 both ran their copy. With ElysiumAPI installed too, 1.0.36 stopped at start; 1.0.38 fixes it. Since 1.0.45 a control steps aside only when COO's own mixin plugin applies its copy: COO 4.7 and newer leave several of their copies out next to Bons and Furious, and with 1.0.42 four controls then ran in neither mod. The 1.0.45 rules were checked on the game's classes and run on a dedicated server with COO 5.1 and on a small client pack.
- **Accelerated Rendering** (tested 1.0.14 with Oculus 1.8.0): works together since 1.0.30; see [`oculus_entity_vertex_reuse`](Oculus#oculus_entity_vertex_reuse). With 1.0.27 the two crashed the game when entities were drawn with shaders on.
- **TaCZ Tweaks**: works together since 1.0.30; `tacz_sync_scope` steps aside while it is installed (see [TaCZ](TaCZ#tacz_sync_scope)). With 1.0.27 the game stopped at start.
- **FastChunkGen** (tested 0.3) and **LighterCitadel** (tested 1.0): run together with 1.0.34 on 6 October 2026 without errors; details on [[Redundant mods]].
- **Bye Pregen** (tested 1.1.2.4 for Forge 1.20.1): run together with 1.0.34 on 6 October 2026 and with 1.0.39 on 10 October 2026 (saving chunks, also next to FastChunkGen 0.31); details on [[Redundant mods]].
- **Mobtimizations** (tested 1.0.1 for Forge 1.20.1, with CoroUtil 1.3.7): run together with 1.0.34 and 1.0.35 in a large pack on 8 October 2026. It changes how monsters pick targets, wander and find paths, and Bons and Furious changes none of those methods; tick times at night were about the same with and without it.
- **More mods run together with 1.0.34** on 6 October 2026, among them Canary, ServerCore, Krypton Reforged, Noisium and Rubidium: the results are on [[Compatibility]], the cases worth knowing on [[Known conflicts and workarounds]].

Which of these mods Bons and Furious replaces, which it only overlaps and which to keep is on [[Redundant mods]].

This is a description of the tested pack, not a universal zero-overlap guarantee. If another mod's transformer changes one of the same methods first, the fingerprint no longer matches and the Bons control skips itself.

## Mods that must *not* be installed together with this one

- **Bons Valkyrien Fixes / Bons to Be Afloat** (any version): folded in at 1.0.15.
- **Bons Worldgen Compatibility 1.0.0**: folded in at 1.0.11.
- **An older `bons_pure_optimizations-<version>.jar`** next to `bons_and_furious-<version>.jar`: the two mod ids would load the same packages twice and Forge refuses to start. Remove the old JAR when updating to 1.0.16 or newer.

The first two would patch the same classes twice.
