# Test results (2026-10-07)

**PASS** for `bons_and_furious-neoforge-1.0.34+mc1.21.1.jar`.

SHA-256: `28ce16731f1ef4192b5d25c5e6e6cb02b2d1d838b6b30d94d2fd423e6ec81895`

Tested with Minecraft 1.21.1, NeoForge 21.1.252 and Temurin Java 21.0.12.1. The same packaged JAR was used in all
15 production runs. The development probe is a separate mod and is absent from the release JAR. Evidence is in
the [qualification receipt](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.34+mc1.21.1/evidence/qualification.json).

| Check | Result |
| --- | --- |
| Gradle build and pinned guard verification | Pass: 166 guarded switches, 1,325 method/class-shape checks, 250 guarded mixins (254 mixin classes in all) |
| Original Forge and NeoForge name audits | Both pass; a deliberately wrong mod ID is rejected |
| Production fingerprints (installed 21.1.252 server and client jars) | No guard differs; 19 methods with reviewed layout variants |
| Mixin crash-class check over 470 mod jars | No crash class |
| Overwrite access audit over 471 mod jars | No overwrite narrower than another mod's access transformer |
| Fields added to record classes | 9 fields on 4 record types, all transient: none is visible to Gson |
| Dragon Mounts Remastered 1.9.2 with a data-pack dragon breed | The published 1.0.33+mc1.21.1 stays at 0 %; this JAR loads the world |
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
| Distant Horizons join fix | Applied in every client run; singleplayer is left alone as designed |
| GeckoLib easing and Iris vertex outputs | Hashes identical to the qualified 1.0.27 port |
| Target coverage | Every guarded switch obtains an APPLY decision in at least one production run |

With a switch's `-Dbons_and_furious.<name>.shadow=true` property set, its helper also computes the original answer for
every call and counts disagreements. The shadow runs made 4,454,229,109 such comparisons across 44
helpers, with 0 mismatches. Helpers whose code no scripted scene reached are listed in the receipt.

The terrain probe uses seed `708193841`, generates a two-chunk decoration margin, then compares the interior 4×4 chunks
at full vertical height in each dimension. Block states use registry names and sorted property names.

## Fixes in this version

- Dragon Mounts Remastered: with a data pack that sets a dragon breed, joining a world stopped at 0 %. Gson failed on
  fields our switches add to record classes (`TagKey`, `Climate.Sampler`, TerraBlender's surface rules, Fusion's
  connection keys); they are transient now.
- `distanthorizons_join_config_resend` (new): Distant Horizons 3.3.3 can drop the server's reply to its session config
  while a client joins, and then shows no distant terrain from the server. The client sends the config again once
  Distant Horizons is ready for the reply.
- `distanthorizons_world_change_biome_reset` no longer loads Distant Horizons classes while a world starts.
- Smaller fixes from Forge 1.0.34: switches that also need a second mod stay off quietly without it,
  `embeddium_weighted_pick_table` stands down next to a mod that replaces its methods, Hostile Villages' pending chunk
  queue is emptied when the server stops, and checks of other mods' classes catch every error.

## Limits and unrelated upstream messages

These are smoke tests, deterministic on/off comparisons and in-game shadow comparisons. They do not establish every
gameplay path, every option combination, long-session stability or a speed improvement. Shader testing used one shader
pack. The Collections Of Optimizations rules are retained but untested on 1.21.1 NeoForge. New target versions may
skip a patch until their changed methods are reviewed. The Distant Horizons join fix acts only when a client joins a
server; these client tests are singleplayer, so on 1.21.1 it was checked to load and stay out of the way, and its effect
was tested on the Forge 1.20.1 build.

The optional test setups show upstream warnings that also appear with the switches off, such as
Spawn's missing `roly_poly` loot item, Scorched's old function and overwrite conflicts between other mods.
