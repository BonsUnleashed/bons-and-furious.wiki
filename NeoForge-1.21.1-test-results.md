# Test results (2026-10-10)

**PASS** for `bons_and_furious-neoforge-1.0.38+mc1.21.1.jar`.

SHA-256: `e5b600a0008c1abadb81e99182873072d8fd0afddca403e4e44e8adcb3edaec9`

Tested with Minecraft 1.21.1, NeoForge 21.1.252 and Temurin Java 21.0.12.1. The same packaged JAR was used in all
16 production runs and in the 3 Sable runs. The development probe is a separate mod and is absent from
the release JAR. Evidence is in the [qualification receipt](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.38+mc1.21.1/evidence/qualification.json).

| Check | Result |
| --- | --- |
| Gradle build and pinned guard verification | Pass: 201 guarded switches, 1,726 method/class-shape checks, 311 guarded mixins (315 mixin classes in all) |
| Original Forge and NeoForge name audits | Both pass; a deliberately wrong mod ID is rejected |
| Production fingerprints (installed 21.1.252 server and client jars) | No guard differs; 33 methods with reviewed layout variants |
| Mixin crash-class check over 488 mod jars, Sable and Create Aeronautics included | No crash class |
| Overwrite access audit over 489 mod jars | No overwrite narrower than another mod's access transformer |
| Fields added to record classes | 9 fields on 4 record types, all transient: none is visible to Gson (the same fields as 1.0.35+mc1.21.1) |
| Dragon Mounts Remastered 1.9.2 with a data-pack dragon breed | Checked in game with 1.0.34+mc1.21.1 (the world loads); the record fields involved are unchanged |
| Sable 2.0.6 + Storage Drawers 13.11.4, dedicated server | Starts and runs; one log line says the drawer count switch leaves Sable's broadcast alone (1.0.35+mc1.21.1 stops here) |
| Create Aeronautics 1.3.2 + Storage Drawers, dedicated server and singleplayer (the reported case) | Both start and run; drawer updates go through Sable's broadcast |
| Production server, base game, switches on vs off | Identical blocks and biome hashes across 3,670,016 blocks in the Overworld, Nether and End |
| Production server, 56 target mods without C2ME and Dynamic Trees (TerraBlender, Oh The Biomes We've Gone and others), on vs off | Identical blocks and biome hashes in all three dimensions |
| Base-game server, shadow mode, 1,200-tick scripted soak | 0 shadow mismatches |
| Server with 60 optional target mods incl. C2ME, shadow, 1,200-tick soak | 0 shadow mismatches |
| Server with 57 target mods without C2ME, shadow, 2,400-tick soak | 0 shadow mismatches |
| Server with ServerCore 1.5.19 | Starts and runs; the spawn gate switch steps aside because ServerCore redirects the same call |
| Server with Generator Accelerator 1.6.2 | Starts and runs; the switches whose methods Generator Accelerator replaces step aside; terrain identical with the switches on and off |
| Server with Bye Pregen 1.1.3.0 | Starts and runs; terrain identical with the switches on and off |
| Iris client, 76 mods, Complementary Reimagined r5.9.3, shadow, 600 world ticks with scripted scenes | World rendered; 0 shadow mismatches |
| Embeddium client without Iris or Sodium, 74 mods, shadow | World rendered; 0 shadow mismatches |
| Iris client with Accelerated Rendering 1.0.14 and shaders, 77 mods, shadow | Pass; 0 shadow mismatches |
| Iris client with Jaden's Nether Expansion 2.4.1 and Aquaculture 2.7.21, 80 mods, shadow | World rendered with their items in the hotbar; 0 shadow mismatches |
| Mob class warm-up | Ran in every run with the switches on: 1,290 to 3,020 classes prepared in 306 to 1,305 ms on a background thread, no warnings; absent with the switches off |
| Distant Horizons join fix | Applied in every client run; singleplayer is left alone as designed |
| GeckoLib easing and Iris vertex outputs | Hashes identical to the qualified 1.0.27 port |
| Target coverage | Every guarded switch obtains an APPLY decision in at least one production run, the 34 new ones included |

With a switch's `-Dbons_and_furious.<name>.shadow=true` property set, its helper also computes the original answer for
every call and counts disagreements. The shadow runs made 4,130,768,623 such comparisons across 64
helpers, with 0 mismatches. Helpers whose code no scripted scene reached are listed in the receipt.

The terrain probe uses seed `708193841`, generates a two-chunk decoration margin, then compares the interior 4×4 chunks
at full vertical height in each dimension. Block states use registry names and sorted property names.

## New in this version

- 34 of the 51 switches Bons and Furious 1.0.36 added (on by default): L_Ender's Cataclysm, Lionfish API
  models, item renderers for Aquaculture and Jaden's Nether Expansion, Distant Horizons, Entity Model Features, and
  Minecraft's entity outlines, chunk saving, advancement triggers, entity selectors, terrain noise, climate search,
  basalt columns, structure search and the structure template cache. 13 more were not needed on 1.21.1 and
  4 target mods have no 1.21.1 NeoForge build.
- Sable (Create Aeronautics) with Storage Drawers no longer stops the game at start.
- A switch that changes another mod's patch steps aside when a third mod cancels that patch (from Forge 1.0.38).
- A mod whose own patch cannot be checked is left as it ships.

## Limits and unrelated upstream messages

These are smoke tests, deterministic on/off comparisons and in-game shadow comparisons. They do not establish every
gameplay path, every option combination, long-session stability or a speed improvement. Shader testing used one shader
pack. The Collections Of Optimizations rules are retained but untested on 1.21.1 NeoForge. New target versions may
skip a patch until their changed methods are reviewed. The switches new in this version were ported by comparing the
1.20.1 and 1.21.1 code and checked here to apply, to match the original answers in shadow mode where the scenes reach
them and to keep the terrain identical; their speed was measured on Forge 1.20.1 only. The Distant Horizons join fix
acts only when a client joins a server; these client tests are singleplayer.

The optional test setups show upstream warnings that also appear with the switches off, such as
Spawn's missing `roly_poly` loot item, Scorched's old function and overwrite conflicts between other mods.
