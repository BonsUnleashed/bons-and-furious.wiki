# Bons and Furious wiki

**Bons and Furious** (mod id `bons_and_furious`; 1.0.15 and earlier: `bons_pure_optimizations`) is a Minecraft 1.20.1 Forge mod that patches specific, measured hot spots in vanilla Minecraft and in 34 optional mods. Every patch is either a *behaviour-preserving optimization* (same answers, less work) or a clearly labelled *fix* for a reproduced stall, crash or defect. Each one has its own switch in `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`), applies only when the exact supported version of its target is installed, and is skipped with a log line otherwise.

This wiki describes **every one of the 78 controls plus the separate Trackwork model repair** in far more detail than the project pages: what the upstream code did, what the patch changes, what is deliberately kept identical, how it was measured, and what to expect when a target is missing or at another version.

| | |
|---|---|
| Current release | **1.0.19** (2026-09-29) — [GitHub release](https://github.com/dialectikproductions/bons-and-furious/releases/tag/v1.0.19) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/bons-and-furious) · [Modrinth](https://modrinth.com/mod/bons-and-furious). New since 1.0.15: two vanilla world-generation controls, a Spawn generation fix for Distant Horizons, a Better Combat lookup, and the `bons_and_furious` technical names; see [[Version history]] and the upgrade note on [[Installation and configuration]]. |
| Requirements | Minecraft **1.20.1**, Forge **47.3.22 or newer** within 47.x (tested with 47.4.16). No mandatory mod dependencies. |
| Contents | 78 switchable controls (67 optimizations, 11 fixes), 93 Forge coremod scripts, 4 switchable mixins, 2 built-in data-pack function fixes, 1 runtime resource repair |
| Targets | Vanilla Minecraft plus 34 optional mods; see [[Compatibility and target versions]] |
| License | GPL-3.0-only, upstream notices retained; source at [github.com/dialectikproductions/bons-and-furious](https://github.com/dialectikproductions/bons-and-furious) |
| Issues | [github.com/dialectikproductions/bons-and-furious/issues](https://github.com/dialectikproductions/bons-and-furious/issues) |

## Start here

- [[Installation and configuration]] — installing on client and server, the config file, JVM overrides, upgrading from the retired companion mods.
- [[How the patches are applied]] — the guard that makes every patch apply-or-skip atomically, the switch plumbing, fingerprints, function packs and the resource repair.
- [[All controls]] — one table with every switch, its target, side, kind and a link to its detailed section.
- [[Measurements and caveats]] — how the numbers on this wiki were produced and what they do and do not claim.
- [[Troubleshooting and log messages]] — what each log line means and how to bisect a problem.
- [[Version history]] — what each release added, and why the version stays below 1.1.0.

## The controls, by area

| Page | Controls | Highlights |
|---|---:|---|
| [[Minecraft itself]] | 5 | Terrain preparation: pass-2 reuse (`NoiseChunk` construction −91 % CPU), shared ground-height estimates (95 % of scans skipped, a 144-chunk run in about half the wall time), density-graph memo (−59.6 % allocation); `/data merge` fast path; client frame pacing |
| [[Structures and world generation]] | 8 | Structurify height-cache retention fix; seven generation-context fixes that stop Distant Horizons / C2ME generation from freezing or crashing the server, the newest for Spawn's zombified-flower search (1.0.19) |
| [[Valkyrien Skies]] | 15 | Ship chunk bookkeeping −87…94 %, physics terrain conversion −65…69 %, collision-check caching, four ship fixes (terrain snapshot order, NaN back-off, weather occlusion, sculk) |
| [[Trackwork model repair]] | — | Five Trackwork wheel/track models repaired at load time (no switch) |
| [[Oculus]] | 8 | Empty shader-graph reset −90 %, vertex conversion −31…34 %, sampler cleanup, buffer affinities, custom uniforms |
| [[Embeddium and ImmediatelyFast]] | 5 | Upload classification −59 %, lazy job lists, direct upload preparation, layer-prefix comparisons |
| [[Distant Horizons and Ryoamic Lights]] | 3 | Cloud culling scalars, ignored-dimension matching, chunk-rebuild loops without boxing |
| [[GeckoLib Architectury and Curios]] | 6 | Primitive easing −49.6 %, Architectury dispatch 19×, Curios lookups and lazy modifier maps |
| [[AmbientSounds and Presence Footsteps]] | 3 | Terrain-scan bound (phase p95 −88 %), biome regex memo, footstep duplicate tracking |
| [[Mobs animation and AI]] | 14 | Fowl Play flight targets in loaded chunks only, Occult bed scan, Butterflies landing rules, animation dispatch guards, Alex's Caves magnetism, Spawn sea life, Hell Strider, Better Combat offhand lookup |
| [[Magic guns and space]] | 6 | Ars Nouveau perks/mana, TaCZ synced data, Ice and Fire reference lists, Ad Astra gravity |
| [[Living Engineering]] | 3 | Recipe index reads, culture control tables, growth/vat reuse |
| [[Data pack function fixes]] | 2 | Scorched buried sandcrabs (−92 % script time), Sakes Structures protected check |

## What this mod is not

- It is **not a claim of a combined FPS or TPS gain**. Every number here measures its named method, phase or reproduction on the historical build it was measured on. Results are not additive. The matched whole-modpack with/without comparison is still pending; see [[Measurements and caveats]].
- It is **not a replacement for your optimization stack**. Keep Embeddium, ImmediatelyFast, ModernFix, FerriteCore, Radium and C2ME. Bons adds separately implemented changes to paths that still did unnecessary work in the tested pack, including some inside those optimization mods.
- It is **not version-agnostic**. Every patch is bound to the tested target version listed on its page. Other versions are left untouched with one `WARN` line.
