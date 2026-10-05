# Qualification — 2026-10-04

## 1.0.30.1+mc1.21.1, 5 October 2026

`bons_and_furious-neoforge-1.0.30.1+mc1.21.1.jar`, SHA-256 `ebcd2416c3451e9063f04ecea3f40e434445f632ebde4bf339b5f288ee866304`. One class differs from 1.0.30+mc1.21.1: the control `vanilla_climate_rtree_flat_bounds` now declares the method it replaces public, because Biolith needs that. The checks further down this page were run on 1.0.30+mc1.21.1 and were not repeated. The checks for the change itself:

| Check | Result |
| --- | --- |
| Dedicated server with Quark 4.1-486 (bundles Biolith 3.0.14), new world | 1.0.30+mc1.21.1 and 1.0.27+mc1.21.1 crash with an `IllegalAccessError`; 1.0.30.1+mc1.21.1 runs |
| The same with TerraBlender 4.1.0.8 added | The earlier build crashes in Biolith's TerraBlender code; 1.0.30.1+mc1.21.1 runs |
| Terrain with Biolith, control on against control off | Identical blocks and biomes across 3,670,016 blocks in the Overworld, Nether and End |
| Without Biolith, 1.0.30.1+mc1.21.1 against 1.0.30+mc1.21.1 | Identical worlds, and the same decision for every switch tested |
| Rebuild from the source ZIP alone | The same JAR, byte for byte |
| Mixin crash-class check over 472 mod jars, method-access check over 473 | No crash class |

Not run for this build: the client checks below. The changed class belongs to world generation and no client code changed.

**PASS** for `bons_and_furious-neoforge-1.0.30+mc1.21.1.jar`.

SHA-256: `351cd7f41311348c307cf6c05c6020dcbc2d25f50d42b4b6672f1320468267d9`

Tested with Minecraft 1.21.1, NeoForge 21.1.252 and Temurin Java 21.0.12.1. The same packaged JAR was used in all
15 production runs. The development probe is a separate mod and is absent from the release JAR. Evidence is in
the [qualification receipt](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.30+mc1.21.1/evidence/qualification.json).

| Check | Result |
| --- | --- |
| Gradle build and pinned guard verification | Pass: 161 guarded switches, 1,296 method/class-shape checks, 239 guarded mixins (243 mixin classes in all) |
| Original Forge and NeoForge name audits | Both pass; a deliberately wrong mod ID is rejected |
| Production fingerprints (installed 21.1.252 server and client jars) | No guard differs; 19 methods with reviewed layout variants |
| Mixin crash-class sweep over 469 mod jars | No crash class |
| Production server, base game, switches on vs off | Identical blocks and biome hashes across 3,670,016 blocks in the Overworld, Nether and End |
| Production server, 56 target mods without C2ME and Dynamic Trees (TerraBlender, Oh The Biomes We've Gone and others), on vs off | Identical blocks and biome hashes in all three dimensions |
| The same with Dynamic Trees | Overworld and End identical; Dynamic Trees grows its Nether fungus trees differently from run to run, with the switches on or off (13,370 and 11,839 blocks between two runs with the same settings) |
| Base-game server, shadow mode, 1,200-tick scripted soak | 0 shadow mismatches |
| Server with 60 optional target mods incl. C2ME, shadow, 1,200-tick soak | 0 shadow mismatches |
| Server with 57 target mods without C2ME, shadow, 2,400-tick soak | 0 shadow mismatches |
| Server with ServerCore 1.5.19 | Starts and runs; the spawn gate switch steps aside because ServerCore redirects the same call (a build without that step-aside does not start) |
| Iris client, 76 mods, Complementary Reimagined r5.9.3, shadow, 600 world ticks with scripted scenes | World rendered (screenshot inspected); 0 shadow mismatches |
| Embeddium client without Iris or Sodium, 74 mods, shadow | World rendered (screenshot inspected); 0 shadow mismatches |
| Iris client with Accelerated Rendering 1.0.14 and shaders, 77 mods, shadow | Pass; 0 shadow mismatches. The published 1.0.27+mc1.21.1 crashes in this same run |
| GeckoLib easing and Iris vertex outputs | 33,924 easing samples and 4,096 Iris vertices: hashes identical to the qualified 1.0.27 port |
| Target coverage | Every guarded switch obtains an APPLY decision in at least one production run |

With a switch's `-Dbons_and_furious.<name>.shadow=true` property set, its helper also computes the original answer for
every call and counts disagreements. The shadow runs made 3,355,149,020 such comparisons across 43
helpers, with 0 mismatches. The largest were the block-state air flag (1,394,869,695), Distant
Horizons' face and biome helpers, TerraBlender's rule memo and the aquifer candidates. Helpers whose code no scripted
scene reached are listed in the receipt.

The terrain probe uses seed `708193841`, generates a two-chunk decoration margin, then compares the interior 4×4 chunks
at full vertical height in each dimension. Block states use registry names and sorted property names.

## Crash fixes

- Accelerated Rendering with Iris: `oculus_entity_vertex_reuse` now overwrites Iris's entity vertex serializer at
  priority 999, so Accelerated Rendering's offset changes apply to it. With the published 1.0.27+mc1.21.1 Minecraft
  crashes while it starts, when Iris loads that serializer.
- Bye Pregen 1.1.3.0: `terrain_final_density_reuse` overwrites `MarkerOrMarked.mapAll` at priority 499, so Bye
  Pregen's own injector into that method is accepted; the published 1.0.27+mc1.21.1 stops the game at start-up.
- `vanilla_model_bone_lookup` also stands down inside another mod's own overwrite of that method, and a switch that
  replaces another mod's mixin steps aside while a third mod refines that mixin through MixinSquared.
- ServerCore 1.5.19: `vanilla_spawn_gate_visibility_memo`, new in 1.0.30, steps aside when ServerCore is installed,
  because both redirect the same call; without that, a server with ServerCore would not start.

## Limits and unrelated upstream messages

These are smoke tests, deterministic on/off comparisons and in-game shadow comparisons. They do not establish every
gameplay path, every option combination, long-session stability or a speed improvement. Shader testing used one shader
pack. The Collections Of Optimizations rules are retained but untested on 1.21.1 NeoForge. New target versions may
skip a patch until their changed methods are reviewed.

Two attempts on one test PC ended in crashes of the Java runtime itself, not of the game: its JIT compiler (while
compiling `NoiseBasedChunkGenerator.doFill`, with no Bons and Furious method in that compilation) and a garbage-collector
thread early in a server start. The identical reruns passed.

The optional fixtures show upstream warnings that also appear with the switches off, such as
Spawn's missing `roly_poly` loot item, Scorched's old function and overwrite conflicts between other mods.
