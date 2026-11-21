# How the patches are applied

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Bons and Furious never ships modified copies of other mods. It changes target classes **while Forge loads them**, through three mechanisms, and every one of them is designed to fail safe: if a target is missing, at another version, or already changed by something else, the patch is skipped and the class is left exactly as it was.

## 1. Mixins and guarded integrations (246 controls, plus two data-pack controls)

From 1.0.20 every code patch is a Mixin class under [`src/bons/furious/mixin/`](https://github.com/BonsUnleashed/bons-and-furious/tree/main/src/bons/furious/mixin) (older helpers live under `src/bons/pure/` and `src/agentcraft/`), with one mixin config per target mod in [`resources/`](https://github.com/BonsUnleashed/bons-and-furious/tree/main/resources) (`bons_and_furious.<mod>.mixins.json`), all sharing the config plugin [`PureMixinPlugin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/config/PureMixinPlugin.java). Up to 1.0.19 the same patches were 93 generated JavaScript coremod scripts; the rewrite was suggested in [issue #1](https://github.com/BonsUnleashed/bons-and-furious/issues/1) so the changes can be read as Java and lifted into upstream pull requests. Each control page names the control's mixins and, for reference, the script that carried it before.

Mixins use SRG names with `remap = false`, the names the game runs with on Forge 1.20.1. Hot paths use `@Overwrite` or the redirect family rather than `@Inject`. Two small mixin libraries, [MixinExtras](https://github.com/LlamaLad7/MixinExtras) 0.5.0 and [MixinSquared](https://github.com/Bawnorton/MixinSquared) 0.3.6-beta.1 (both MIT), are bundled as Jar-in-Jar.

### The guard

Each control's mixins are listed in [`patches/<mod>.json`](https://github.com/BonsUnleashed/bons-and-furious/tree/main/patches) together with every method they depend on and the **SHA-256 fingerprint of that method's bytecode in the tested build**; the build writes them into `bons_and_furious.guards.tsv` inside the JAR. [`Guards`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/guard/Guards.java) decides once per switch, before the first of its mixins is prepared, by reading every listed method through Mixin's own bytecode provider and fingerprinting it:

1. **Disabled?** If the config sets the key to `false`, none of the switch's mixins apply and the log gets `INFO … <key> is disabled by config; <class> is left unchanged`.
2. **Fingerprints.** Every listed method must exist and match. A single differing opcode or operand, for example from another mod's transformer that ran first, or a target compiled from different source at the same version number, fails the check.
3. **All or nothing.** When any method differs, none of the switch's mixins apply (a patch spread over several classes never applies halfway) and the log gets one line per target class: `WARN … <key> skipped for <class> because the installed class does not match the supported version (<reason>); the class is left unchanged`.
4. **Success** is logged at `DEBUG` level as `<key> applied to <class>`.

Some guards list a whole class's declared-method set (`*`) when a patch relies on a class having no other way into a structure. One control, `etf_sprite_texture_id_memo`, cancels another mod's mixin through MixinSquared while its own replacement applies; the cancelled mixin is part of that switch's fingerprint set, so an unknown build of that mod keeps its own mixin. Since 1.0.38 the guard also asks MixinSquared whether another mod removes a mixin that a switch changes (some controls work inside another mod's mixin through MixinSquared's `@TargetHandler`). If one does, the switch steps aside with one `INFO` line that names that mod. Collections Of Optimizations 4.6 removes ElysiumAPI's biome mixin, and next to it 1.0.36's `elysium_lean_replacer` stopped the game at start.

Since 1.0.46 the guard knows three more cases. A guard line can name a second build of its method (for example Forge 47.4.16 and 47.4.28); the switch applies when every line matches one and the same build. A switch whose change a newer build of its target now makes itself keeps its old fingerprints and, on that build or a later one, stands down with one `INFO` line (`fixed upstream in <mod> <version>, stands down`) instead of the `WARN` above. A line that only checks another mod's hook on the same code counts as met while that mod is not installed; up to 1.0.42 such a line kept the whole switch off when the other mod was missing.

Since 1.0.49 the guard table fails closed: if Bons and Furious cannot read its own guard table (a damaged or hand-edited jar), it applies no patch at all, leaves every other mod's patches alone and writes one `ERROR` line that names the bad line. Before, one bad line could let every patch apply without its checks. A switch can also name a known other build of its mod that it must not run on; on that build it stays off quietly, with one debug line instead of the version warning. And a switch whose mod is not installed is simply off as not installed, even when other parts of its check also differ, so packs without that mod get no version warning about it.

For targets whose licences do not permit redistributing rewritten method bodies (Terramity, Goblins Tyranny, Under the Moon, Spawn, Better Combat, Cryptic Foes, ChunkSending, Structurify and others; see `NOTICE.md`), and for Minecraft and Forge themselves, the mixins contain only our own code attached with targeted injections; the unchanged instructions stay in the installed class. Where Mixin can only change such a method by replacing it whole, the replacement is written from the method's behaviour and marked `@Overwrite` with a reason in the source. For MIT, LGPL and GPL targets some mixins carry a modified copy of a target method, distributed with the source and the upstream notice.

### Options of other mods given back (since 1.0.22)

Four controls do not patch a method at all: they switch an option of Radium Re-Reforged or ModernFix back on that those mods turn off whenever C2ME is installed. Their mixin config `bons_and_furious.c2me_compat.mixins.json` has priority 900, so Mixin prepares it after every config plugin has loaded (when Radium and ModernFix have built their options) and before theirs. Its plugin, [`C2meCompatPlugin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/compat/C2meCompatPlugin.java), flips an option only when C2ME was the only reason it was off, the user's own config does not set it, the C2ME module that replaces it really is off, and the guarded methods match the tested builds; the trigger mixins that name the patched classes are never applied themselves. Details and the log lines are on [Radium Re-Reforged](Radium-Re-Reforged#how-an-option-is-given-back).

### How the switch reaches a mixin

`PureMixinPlugin` is a Mixin config plugin, which Forge initialises before the game's main class is loaded and therefore before any target class is transformed. Its `onLoad` calls [`PureConfig.load()`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/config/PureConfig.java), which reads the file and publishes the result as JVM system properties:

| Property | Meaning |
|---|---|
| `bons_and_furious.config.loaded=true` | the file was processed |
| `bons_and_furious.disabled.<key>=true` / `false` | the resolved state of each switch |

`shouldApplyMixin` then asks the guard for every mixin of a guarded switch, and consults the switch directly for the four mixins that predate 1.0.20 (`vanilla_data_merge_unchanged`, `terrain_density_memo`, `frame_pacing`; they log `INFO … <key> is disabled by config; <mixin> is not applied to <class>` when off). A property set on the command line (`-Dbons_and_furious.disabled.<key>=true`) is honoured even if the file says `true`. In 1.0.15 and earlier both properties start with `bons_pure.` instead; newer builds still accept `-Dbons_pure.disabled.<key>=true` on the command line.

One mixin has no switch: `TrackworkResources` (see [[Trackwork model repair]]). The helper class `agentcraft.pure.EncodedBurst`, which *Kismet Gigabyte* calls, has no switch either, because the optimized code lives in the Kismet JAR.

## 2. Built-in data-pack function fixes (2 controls)

Two controls replace `.mcfunction` files of data-pack style mods (Scorched, Sakes Structures) with cheaper equivalents. They are handled by [`FunctionFixPacks`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/fixes/FunctionFixPacks.java) on Forge's `AddPackFindersEvent` for server data:

- `bons_and_furious_packs/index.json` lists each fix with its key, target mod id and the **SHA-256 of every original function it replaces**.
- A fix is registered only when **all four** hold: its switch is on, the target mod is installed, every original function is byte-identical to the version the fix was written for, and the pack can be read. Otherwise nothing is registered and the log gets one `WARN` (`… skipped for <mod> because the installed <path> does not match the supported version`). An updated Scorched or Sakes therefore keeps its own functions.
- Registered packs are **required** (always enabled, cannot be turned off with `/datapack`) and sit at the **top** of the stack, so they override the mod's own functions but a world data pack of yours placed above them would still win.
- For Scorched the fixed functions are not shipped as text: the two original functions are read from the installed Scorched JAR and repaired **in memory** (`InstalledFunctionPack`), which respects Scorched's custom license. The Sakes fix ships as a small bundled pack.

Log on success: `… applied to mr_scorched (2 original functions verified)`.

## 3. Runtime resource repair (no switch)

The five Trackwork block models that reference a missing parent are repaired by a Mixin into Forge's `DelegatingPackResources` (the `mod_resources` pack) that serves a corrected copy of the installed model file, only when the file's SHA-256 matches the reviewed version. No Trackwork geometry is shipped. Details on [[Trackwork model repair]].

## What "supported version" means

Each control's page names the exact target build it was written against (for example *Oculus 1.8.0*, *Valkyrien Skies 2.4.11*). The guard does not compare version strings; it compares **bytecode**. So:

- a newer or older build whose patched methods happen to be byte-identical still gets the patch;
- a build at the same version number whose methods differ (a re-release, a fork, another mod's coremod that ran first) is skipped;
- a missing target is simply never loaded, so its mixins never apply (there is no log line for an absent mod).

## Why the mods.toml declares every target optional with an open range

Forge 47 refuses to boot when an *optional* dependency is present at a version outside its declared range. Earlier Bons builds pinned exact target versions (`[4.8.4]`, `[5.14.1+1.20.1]`, …) and would have blocked any pack with a different GeckoLib, Curios, Oculus, Ad Astra or Distant Horizons. Since 1.0.9 every target is `mandatory=false`, `versionRange="[0,)"`, `ordering="AFTER"`, and version safety is enforced by the bytecode guard instead.


## Guard fingerprints and Forge (1.0.26)

The build now replays Forge's field-to-method coremod before calculating fingerprints. The runtime bytecode provider sees that coremod's output; a raw-JAR fingerprint of ItemStack would incorrectly skip Farmer's Delight's control. The replay was cross-checked against Forge's real transformer on all 318 methods of its eight affected classes on both sides.

The four 1.0.25 integrations are detailed under [[Minecraft]], [[Distant Horizons]] and [[Radium Re-Reforged]]. They preserve the user's explicit settings and check the relevant active modules before applying.
