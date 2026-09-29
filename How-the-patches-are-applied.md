# How the patches are applied

Bons and Furious never ships modified copies of other mods. It changes target classes **while Forge loads them**, through four mechanisms, and every one of them is designed to fail safe: if a target is missing, at another version, or already changed by something else, the patch is skipped and the class is left exactly as it was.

## 1. Forge coremod scripts (93 scripts, 73 controls)

Most controls are JavaScript coremod scripts under [`resources/coremods/`](https://github.com/dialectikproductions/bons-and-furious/tree/main/resources/coremods), registered in `META-INF/coremods.json`; their file names start with `bons_and_furious-` or `furiousN-` (1.0.15 and earlier: `bons_pure_optimizations-` and `pureN-`). Forge's CoreModEngine runs each script's transformer on the ASM `ClassNode` of its target class.

Every script starts with three declarations that the guard and the log lines use:

```javascript
var BONS_KEY = "architectury_event_dispatch";                 // the config switch
var BONS_SCRIPT = "bons_and_furious-EventFactory.js";         // this file
var BONS_TARGET = "dev.architectury.event.EventFactory";      // the class it transforms
```

### The atomic guard

Since 1.0.9 every script's transformer is wrapped by the same guard (in the repository it is the prelude of each script; the original lives in the build tooling as `guard.js`). It works like this:

1. **Disabled?** If the configuration was loaded and `bons_and_furious.disabled.<key>` is `true`, log `INFO … is disabled by config; <class> is left unchanged` and return the class untouched. If the configuration was somehow *not* loaded before the transform ran, log a `WARN` and apply the patch anyway (fail-open, so a loading-order surprise cannot silently disable everything).
2. **Snapshot.** Copy the class's method list, field list, interface list, access flags, superclass, generic signature and class-file version.
3. **Transform.** Run the script body. The body must return the same `ClassNode`; after it runs, the guard checks that no method or field is now declared twice (which is how an "add a method" patch would misfire on a newer class that already has it).
4. **Any failure → restore.** If the body throws, if an anchor is not found, if a fingerprint does not match, or if the member check fails, the guard puts every snapshot back and logs one line (prefixed `Bons Pure Optimizations:` in 1.0.15 and earlier):

   ```text
   WARN Bons and Furious: <key> skipped for <class> because the installed class does not match the supported version (<reason>); the class is left unchanged
   ```

   Before 1.0.9 the scripts threw inside Forge's transformer, which logs an error and could leave a half-patched class. Now the outcome is always all-or-nothing.
5. **Success** is logged at `DEBUG` level as `<key> applied to <class>`.

### Fingerprints

Scripts built from 1.0.12 onward (the `furious10-*`, `furious13-*`, `furious14-*`, `furious15-*`, `furious16-*`, `furious18-*` and `furious19-*` files) additionally verify an **opcode-and-operand fingerprint of every method they replace or extend** before touching anything (`bonsVerify(...)` lines at the top of the transformer). The nine vanilla terrain scripts of 1.0.16 and 1.0.18 replace whole methods of `NoiseChunk` and `DensityFunctions` classes and are the strictest: a single differing opcode or operand in the target method, for example from another mod's coremod that ran first, makes them skip. A target compiled from different source, even at the same version number, fails the fingerprint and is skipped. The earlier scripts rely on their instruction anchors plus the guard; a mismatch there also ends in the skip path, because an anchor that is not found throws.

For a handful of targets whose licenses do not permit redistributing rewritten method bodies (Terramity, Goblins Tyranny, Under the Moon, Spawn, Better Combat and others; see `NOTICE.md`), the scripts carry **only the added instructions** and read the unchanged instruction bodies from the installed class at runtime, again behind exact fingerprints. That is why those scripts are short.

### How the switch reaches a script

[`PureMixinPlugin`](https://github.com/dialectikproductions/bons-and-furious/blob/main/src/bons/pure/config/PureMixinPlugin.java) is a Mixin config plugin, which Forge initialises before the game's main class is loaded and therefore before any coremod transforms a mod class. Its `onLoad` calls [`PureConfig.load()`](https://github.com/dialectikproductions/bons-and-furious/blob/main/src/bons/pure/config/PureConfig.java), which reads the file and publishes the result as JVM system properties:

| Property | Meaning |
|---|---|
| `bons_and_furious.config.loaded=true` | the file was processed |
| `bons_and_furious.disabled.<key>=true` / `false` | the resolved state of each switch |

The scripts read these with `ASMAPI.getSystemPropertyFlag`. A property set on the command line (`-Dbons_and_furious.disabled.<key>=true`) is honoured even if the file says `true`. In 1.0.15 and earlier both properties start with `bons_pure.` instead; newer builds still accept `-Dbons_pure.disabled.<key>=true` on the command line.

## 2. Mixins (4 switchable, 1 always on)

Three controls are Mixins rather than scripts because they target vanilla classes or need injection semantics:

| Mixin config | Mixin | Switch |
|---|---|---|
| `bons_and_furious.mixins.json` | `agentcraft.pure.mixin.DataCommandsMixin` | `vanilla_data_merge_unchanged` |
| `terrain_efficiency.mixins.json` | `agentcraft.terrain.mixin.NoiseChunkMixin`, `HolderHolderMixin` | `terrain_density_memo` |
| `bons_and_furious_pacing.mixins.json` | `bons.pure.pacing.mixin.MinecraftPacingMixin` | `frame_pacing` |
| `bons_and_furious_valkyrien.mixins.json` | `…bons_valkyrien_fixes.mixin.TrackworkResources` | none (see [[Trackwork model repair]]) |

In 1.0.15 and earlier the three renamed configs are `bons_pure_optimizations.mixins.json`, `bons_pure_pacing.mixins.json` and `bons_pure_valkyrien.mixins.json`; `terrain_efficiency.mixins.json` and the Mixin class names are unchanged.

`PureMixinPlugin.shouldApplyMixin` consults the switch and logs `INFO … is disabled by config; <mixin> is not applied to <class>` when it is off. One accessor, `agentcraft.pure.mixin.RecipeManagerAccess`, always applies: it is a shared invoker that *Living Engineering* links against, and a missing invoker implementation would crash that mod with an `AbstractMethodError`. It adds no behaviour of its own. The same is true of the helper class `agentcraft.pure.EncodedBurst`, which *Kismet Gigabyte* calls; it has no switch because the optimized code lives in the Kismet JAR.

## 3. Built-in data-pack function fixes (2 controls)

Two controls replace `.mcfunction` files of data-pack style mods (Scorched, Sakes Structures) with cheaper equivalents. They are handled by [`FunctionFixPacks`](https://github.com/dialectikproductions/bons-and-furious/blob/main/src/bons/pure/fixes/FunctionFixPacks.java) on Forge's `AddPackFindersEvent` for server data:

- `bons_and_furious_packs/index.json` lists each fix with its key, target mod id and the **SHA-256 of every original function it replaces**.
- A fix is registered only when **all four** hold: its switch is on, the target mod is installed, every original function is byte-identical to the version the fix was written for, and the pack can be read. Otherwise nothing is registered and the log gets one `WARN` (`… skipped for <mod> because the installed <path> does not match the supported version`). An updated Scorched or Sakes therefore keeps its own functions.
- Registered packs are **required** (always enabled, cannot be turned off with `/datapack`) and sit at the **top** of the stack, so they override the mod's own functions but a world data pack of yours placed above them would still win.
- For Scorched the fixed functions are not shipped as text: the two original functions are read from the installed Scorched JAR and repaired **in memory** (`InstalledFunctionPack`), which respects Scorched's custom license. The Sakes fix ships as a small bundled pack.

Log on success: `… applied to mr_scorched (2 original functions verified)`.

## 4. Runtime resource repair (no switch)

The five Trackwork block models that reference a missing parent are repaired by a Mixin into Forge's `DelegatingPackResources` (the `mod_resources` pack) that serves a corrected copy of the installed model file, only when the file's SHA-256 matches the reviewed version. No Trackwork geometry is shipped. Details on [[Trackwork model repair]].

## What "supported version" means

Each control's page names the exact target build it was written against (for example *Oculus 1.8.0*, *Valkyrien Skies 2.4.11*). The guard does not compare version strings; it compares **bytecode**. So:

- a newer or older build whose patched methods happen to be byte-identical still gets the patch;
- a build at the same version number whose methods differ (a re-release, a fork, another mod's coremod that ran first) is skipped;
- a missing target is simply never loaded, so its scripts never run (there is no log line for an absent mod).

## Why the mods.toml declares every target optional with an open range

Forge 47 refuses to boot when an *optional* dependency is present at a version outside its declared range. Earlier Bons builds pinned exact target versions (`[4.8.4]`, `[5.14.1+1.20.1]`, …) and would have blocked any pack with a different GeckoLib, Curios, Oculus, Ad Astra or Distant Horizons. Since 1.0.9 every target is `mandatory=false`, `versionRange="[0,)"`, `ordering="AFTER"`, and version safety is enforced by the bytecode guard instead.
