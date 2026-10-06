# Qualification — 2026-10-06

**PASS** for `bons_and_furious-neoforge-1.0.33+mc1.21.1.jar`.

SHA-256: `ff5e8bf07015e91b6cb55da17db6ed77610b8e5df55b5f73e6b08ae84ac8aad3`

Tested with Minecraft 1.21.1, NeoForge 21.1.252 and Temurin Java 21.0.12.1. The same packaged JAR was used in all
18 production runs. The development probe is a separate mod and is absent from the release JAR. Evidence is in
the [qualification receipt](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.33+mc1.21.1/evidence/qualification.json).

| Check | Result |
| --- | --- |
| Gradle build and pinned guard verification | Pass: 165 guarded switches, 1,320 method/class-shape checks, 246 guarded mixins (250 mixin classes in all) |
| Original Forge and NeoForge name audits | Both pass; a deliberately wrong mod ID is rejected |
| Production fingerprints (installed 21.1.252 server and client jars) | No guard differs; 19 methods with reviewed layout variants |
| Mixin crash-class sweep over 472 mod jars | No crash class |
| Overwrite access audit over 472 mod jars | No overwrite narrower than another mod's access transformer |
| Production server, base game, switches on vs off | Identical blocks and biome hashes across 3,670,016 blocks in the Overworld, Nether and End |
| Production server, 56 target mods without C2ME and Dynamic Trees (TerraBlender, Oh The Biomes We've Gone and others), on vs off | Identical blocks and biome hashes in all three dimensions |
| Base-game server, shadow mode, 1,200-tick scripted soak | 0 shadow mismatches |
| Server with 60 optional target mods incl. C2ME, shadow, 1,200-tick soak | 0 shadow mismatches |
| Server with 57 target mods without C2ME, shadow, 2,400-tick soak | 0 shadow mismatches |
| Server with ServerCore 1.5.19 | Starts and runs; the spawn gate switch steps aside because ServerCore redirects the same call |
| Server with Generator Accelerator 1.6.2 | Starts and runs; the beardifier and climate column switches step aside because Generator Accelerator replaces both methods; terrain identical with the switches on and off. The published 1.0.30.1+mc1.21.1 stops at the first world load in this same run |
| Server with Bye Pregen 1.1.3.0 | Starts and runs; terrain identical with the switches on and off |
| Iris client, 76 mods, Complementary Reimagined r5.9.3, shadow, 600 world ticks with scripted scenes | World rendered; 0 shadow mismatches |
| Embeddium client without Iris or Sodium, 74 mods, shadow | World rendered; 0 shadow mismatches |
| Iris client with Accelerated Rendering 1.0.14 and shaders, 77 mods, shadow | Pass; 0 shadow mismatches |
| GeckoLib easing and Iris vertex outputs | Hashes identical to the qualified 1.0.27 port |
| Target coverage | Every guarded switch obtains an APPLY decision in at least one production run |

With a switch's `-Dbons_and_furious.<name>.shadow=true` property set, its helper also computes the original answer for
every call and counts disagreements. The shadow runs made 5,041,386,399 such comparisons across 44
helpers, with 0 mismatches. Helpers whose code no scripted scene reached are listed in the receipt.

The terrain probe uses seed `708193841`, generates a two-chunk decoration margin, then compares the interior 4×4 chunks
at full vertical height in each dimension. Block states use registry names and sorted property names.

## Fixes in this version

- Generator Accelerator 1.6.2 (NeoForge 1.21.1) replaces `Beardifier.compute` with its own version; with
  1.0.30+mc1.21.1 or 1.0.30.1+mc1.21.1 the game stops at the first world load. The beardifier switch, and the new climate
  column switch whose method Generator Accelerator also replaces, now step aside when it is installed.
- Distant Horizons' SQL script lookup index was never switched on in 1.0.30+mc1.21.1 and 1.0.30.1+mc1.21.1 (a version
  check did not accept the loader libraries' build suffix). It works now: 4,446 shadow-checked lookups, 0 mismatches.
- The three NoiseChunk switches stand down when another mod hooks the same calls, as in the Forge 1.0.33 release; next
  to C2ME's density-function compiler they do.

## Limits and unrelated upstream messages

These are smoke tests, deterministic on/off comparisons and in-game shadow comparisons. They do not establish every
gameplay path, every option combination, long-session stability or a speed improvement. Shader testing used one shader
pack. The Collections Of Optimizations rules are retained but untested on 1.21.1 NeoForge. New target versions may
skip a patch until their changed methods are reviewed.

The optional fixtures show upstream warnings that also appear with the switches off, such as
Spawn's missing `roly_poly` loot item, Scorched's old function and overwrite conflicts between other mods.
