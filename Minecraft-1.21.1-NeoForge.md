# Minecraft 1.21.1 / NeoForge

This is the Minecraft 1.21.1 port of Bons and Furious 1.0.47. It uses mod ID `bons_and_furious`, version
`1.0.47+mc1.21.1`, and requires Java 21 and NeoForge 21.1.252 or newer. Minecraft is restricted to exactly 1.21.1.
The tested loader is 21.1.252; later loaders are not automatically qualified.

[Download 1.0.47+mc1.21.1](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.0.47%2Bmc1.21.1). This is a separate build from Forge 1.20.1.

## Install

Put `bons_and_furious-neoforge-1.0.47+mc1.21.1.jar` in the `mods` folder of a Minecraft 1.21.1 NeoForge instance. Optional
target mods are not required; their patches only apply when the relevant targets and method fingerprints match.
MixinSquared is bundled; NeoForge supplies MixinExtras.

The first launch creates `config/bons_and_furious.properties`. Set a switch to `false` and restart to disable it.
Existing JVM disable flags remain supported. Client rendering patches only run on clients. The same JAR works on
dedicated servers, where client-only target mods should not be installed.

## Added in 1.0.47

49 controls added since the previous NeoForge release, including the TerraBlender saved surface-rule missing-noise fix. Current surface-rule errors still report normally. Other additions target repeated entity, collision, item, parsing and resource-pack work. See the coverage and test-results pages for supported versions and exercised behavior.

## Added in 1.0.42

`jei_join_recipe_deferral` spreads JEI anvil-book and grindstone recipe work across frames after joining. It ships off; enable it if you accept those recipes appearing later. Tested against JEI 19.51.0.418, including a disconnect and rejoin and recipes added by a later plugin.

`vanilla_spawn_area_preload` prepares spawn terrain before the first login and ships on. It does not add ticking entities or change the forced-chunk set.

Four Ben's Sharks controls reduce empty-queue work, unrelated tick listeners and item-animation checks, and share compatible prey searches. Tested against the author's NeoForge 1.2.6 beta, not Forge 1.3.0. The beta's upstream potion-effect limitations still apply.

## Coverage and compatibility

The port ships **260 controls**: 256 switches guarded by 2,510 method or class-shape checks, three legacy mixin controls and the Scorched function fix. Bons and Furious 1.0.47 has 384 controls in all; 64 are retired on this port because the target changed or already does the work, and 60 depend on unavailable target mods. [[NeoForge 1.21.1 control coverage]] accounts for every control. All 211 controls from the previous NeoForge release are retained.

The Oculus-prefixed switches target Iris. The tested Iris pairing is Iris 1.8.12 with Sodium 0.6.13. Embeddium 1.0.15
is tested separately; do not combine Embeddium with Sodium/Iris. Embeddium owns model bone lookup when installed.
Native Lithium owns block-entity state and POI indexing when installed. The Radium compatibility paths apply to Radium
0.13.1, not native Lithium.

Some switches step aside on purpose because another mod replaces the same code: seven with C2ME
(`0.4.0-alpha.0.122+1.21.1`, the reviewed build), whose density-function compiler also makes the three NoiseChunk
switches stand down; four with Radium 0.13.1; one with native Lithium's game-event dispatch; one with ServerCore 1.5.19;
six with Generator Accelerator 1.6.2; one with Structurify 2.0.42; one with Bye Pregen 1.1.3.0; and the beardifier
switch whenever another mod adds code to `Beardifier`. The game log names each one and the reason. Distant Horizons direct reads stay disabled when
C2ME's replacement chunk IO is active.

With Sable 2.0.6 (Create Aeronautics) and Storage Drawers, `storagedrawers_count_sync_holders` leaves Sable's
`PlayerList.broadcast` alone and says so in one log line; ports before 1.0.38+mc1.21.1 stopped at start with this pair.

With Bye Pregen 1.1.3.1, `vanilla_chunk_palette_direct_nbt` leaves the chunk sections that Bye Pregen keeps in its
own block storage to the regular writer and says so in one log line. With 1.0.38+mc1.21.1, chunks that were still
being generated were not saved whenever Bye Pregen's own chunk saver was off, which happens when another mod listens
for chunk saves; 1.0.39+mc1.21.1 fixes it.

`frame_pacing` queues its FPS limiter call for the display update, which runs it just before the buffer swap.
Minecraft handles mouse clicks and key presses while the limiter waits, so before 1.0.41+mc1.21.1 a crash in a menu
click or key press had a Bons and Furious method in its stack trace even when another mod or a data pack caused it.
Now no method of this mod is on that stack; the pacing is unchanged.

`radium_experimental_tickets_spawning` is off by default since 1.0.41+mc1.21.1, as in Forge 1.0.40: on Forge 1.20.1,
Radium's experimental mob-cap count crashed a server when another mod moved players off the server thread. A config
file written by an earlier version keeps its value.

The foreign-patch coordination mechanism reads NeoForge's `[[mixins]]` metadata, including side lists and
`requiredMods`. Its Collections Of Optimizations rules are retained for matching declared mixins; no 1.21.1 NeoForge
build of that mod exists to test them against. Missing, changed or unknown targets stay unpatched.

Exact dependency versions, authors, licenses and hashes are in
[upstream-credits.json](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.47%2Bmc1.21.1/source/upstream-credits.json). They describe development targets, including targets
inspected and then retired, not required installation lists.

Celestisynth 1.3.9 and Distant Horizons 3.3.3 have a world-generation interaction in Wintereis spikes, reproduced with every Bons and Furious control disabled. This release does not fix that combination.

## Validation

See [[NeoForge 1.21.1 test results]] and the accompanying qualification receipt for the exact tested artifact and
runtime results. The checks cover production server loading, optional mod integrations, in-world client rendering,
deterministic enabled/disabled comparisons and in-game shadow comparisons. They are not a comprehensive modpack or
long-session test. No 1.20.1 performance claim is reused for this port.

## Build

Download the [source ZIP](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.0.47%2Bmc1.21.1), enter its `source` directory, and use Python 3.11+ and a Java 21
JDK:

```text
python fetch_targets.py
gradlew.bat build
```

On Unix, use `./gradlew build`. The wrapper pins Gradle 9.2.1 and the build pins ModDevGradle 2.0.148 and NeoForge
21.1.252. The first build needs network access. `fetch_targets.py` verifies publisher SHA-1 values from
`targets.lock.json` and extracts nested compile targets. It writes into sibling `targets` and `targets-nested`
directories. It does not install those mods into a game.

`build` checks all fingerprints against the pinned targets and refuses a stale guard table. Do not refresh fingerprints
merely to silence a mismatch: review the target's behavior first. Thirty-three methods have explicitly reviewed alternate
fingerprints for the equivalent NeoForm development and Mojang production instruction layouts (41 guard
entries). No wildcard hashes are accepted.

The output is in `build/libs/`. `src/probe` is a separate qualification mod; `gradlew.bat probeJar` builds it
separately. It is excluded from the release JAR. The archive order, timestamps and compression are deterministic.

License: GPL-3.0-only; see [LICENSE](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.47%2Bmc1.21.1/source/LICENSE) and [NOTICE.md](https://github.com/BonsUnleashed/bons-and-furious/blob/v1.0.47%2Bmc1.21.1/source/NOTICE.md). Optional target
JARs, Minecraft, shader packs, game worlds and local account data are not included in the source archive.
