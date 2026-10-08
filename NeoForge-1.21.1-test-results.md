# Test results (2026-10-09)

**PASS** for `bons_and_furious-neoforge-1.0.35+mc1.21.1.jar`.

SHA-256: `9c846abbf874ee01a7df2500b13363737afa4faa81f1800c6f0ca23275ce481a`

Tested with Minecraft 1.21.1, NeoForge 21.1.252 and Temurin Java 21.0.12.1. The same packaged JAR was used in all
15 production runs. The development probe is a separate mod and is absent from the release JAR. Evidence is in
the [qualification receipt](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.35+mc1.21.1/evidence/qualification.json).

| Check | Result |
| --- | --- |
| Gradle build and pinned guard verification | Pass: 167 guarded switches, 1,326 method/class-shape checks, 251 guarded mixins (255 mixin classes in all) |
| Original Forge and NeoForge name audits | Both pass; a deliberately wrong mod ID is rejected |
| Production fingerprints (installed 21.1.252 server and client jars) | No guard differs; 19 methods with reviewed layout variants |
| Mixin crash-class check over 470 mod jars | No crash class |
| Overwrite access audit over 471 mod jars | No overwrite narrower than another mod's access transformer |
| Fields added to record classes | 9 fields on 4 record types, all transient: none is visible to Gson (the same fields as 1.0.34+mc1.21.1) |
| Dragon Mounts Remastered 1.9.2 with a data-pack dragon breed | Checked in game with 1.0.34+mc1.21.1 (the world loads); this JAR has the same record fields and changes no class that build had |
| Production server, base game, switches on vs off | Identical blocks and biome hashes across 3,670,016 blocks in the Overworld, Nether and End |
| Production server, 56 target mods without C2ME and Dynamic Trees (TerraBlender, Oh The Biomes We've Gone and others), on vs off | Identical blocks and biome hashes in all three dimensions |
| Base-game server, shadow mode, 1,200-tick scripted soak | 0 shadow mismatches |
| Server with 60 optional target mods incl. C2ME, shadow, 1,200-tick soak | 0 shadow mismatches |
| Server with 57 target mods without C2ME, shadow, 2,400-tick soak | 0 shadow mismatches |
| Server with ServerCore 1.5.19 | Starts and runs; the spawn gate switch steps aside because ServerCore redirects the same call |
| Server with Generator Accelerator 1.6.2 | Starts and runs; the beardifier and climate column switches step aside because Generator Accelerator replaces both methods; terrain identical with the switches on and off |
| Server with Bye Pregen 1.1.3.0 | Starts and runs; terrain identical with the switches on and off |
| Iris client, 76 mods, Complementary Reimagined r5.9.3, shadow, 600 world ticks with scripted scenes | World rendered; 0 shadow mismatches |
| Embeddium client without Iris or Sodium, 74 mods, shadow | World rendered; 0 shadow mismatches |
| Iris client with Accelerated Rendering 1.0.14 and shaders, 77 mods, shadow | Pass; 0 shadow mismatches |
| Mob class warm-up (new) | Ran in every run with the switches on, dedicated servers and singleplayer alike: 1,290 to 2,967 classes prepared in 289 to 1,563 ms on a background thread, no warnings; absent with the switches off |
| Distant Horizons join fix | Applied in every client run; singleplayer is left alone as designed |
| GeckoLib easing and Iris vertex outputs | Hashes identical to the qualified 1.0.27 port |
| Target coverage | Every guarded switch obtains an APPLY decision in at least one production run |

With a switch's `-Dbons_and_furious.<name>.shadow=true` property set, its helper also computes the original answer for
every call and counts disagreements. The shadow runs made 2,599,359,486 such comparisons across 45
helpers, with 0 mismatches. Helpers whose code no scripted scene reached are listed in the receipt.

The terrain probe uses seed `708193841`, generates a two-chunk decoration margin, then compares the interior 4×4 chunks
at full vertical height in each dimension. Block states use registry names and sorted property names.

## New in this version

- `vanilla_mob_class_warmup` (new, both sides): the first time each kind of mob spawns in a session, the server loads
  and checks that mob's code and the code of its behaviour on its main thread, and when night falls many kinds spawn
  for the first time within seconds. Once a world or server has started, a background thread now loads and checks
  that code ahead of time. Nothing is created and no mob code runs early.

## Limits and unrelated upstream messages

These are smoke tests, deterministic on/off comparisons and in-game shadow comparisons. They do not establish every
gameplay path, every option combination, long-session stability or a speed improvement. Shader testing used one shader
pack. The Collections Of Optimizations rules are retained but untested on 1.21.1 NeoForge. New target versions may
skip a patch until their changed methods are reviewed. The mob class warm-up was checked for correctness on 1.21.1;
its effect on lag spikes was measured with the Forge 1.20.1 build. The Distant Horizons join fix acts only when a
client joins a server; these client tests are singleplayer, so on 1.21.1 it was checked to load and stay out of the
way, and its effect was tested on the Forge 1.20.1 build.

The optional test setups show upstream warnings that also appear with the switches off, such as
Spawn's missing `roly_poly` loot item, Scorched's old function and overwrite conflicts between other mods.
