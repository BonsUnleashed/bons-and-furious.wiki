# Bons and Furious wiki

**Bons and Furious** (mod id `bons_and_furious`; 1.0.15 and earlier: `bons_pure_optimizations`) is a Minecraft 1.20.1 Forge mod that patches specific, measured hot spots in vanilla Minecraft and in 35 optional mods. Every patch is either a *behaviour-preserving optimization* (same answers, less work) or a clearly labelled *fix* for a reproduced stall, crash or defect. Each one has its own switch in `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`), applies only when the exact supported version of its target is installed, and is skipped with a log line otherwise.

This wiki describes **every one of the 84 controls plus the separate Trackwork model repair** in far more detail than the project pages: what the upstream code did, what the patch changes, what is deliberately kept identical, how it was measured, and what to expect when a target is missing or at another version.

| | |
|---|---|
| Current release | **1.0.21** (2026-09-30) — [GitHub release](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.0.21) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/bons-and-furious) · [Modrinth](https://modrinth.com/mod/bons-and-furious). New since 1.0.19: every patch is a mixin (1.0.20), nine more optimizations and two new targets (1.0.21); see [[Version history]]. |
| Requirements | Minecraft **1.20.1**, Forge **47.3.22 or newer** within 47.x (tested with 47.4.16). No mandatory mod dependencies. |
| Contents | 84 switchable controls (73 optimizations, 11 fixes), 103 mixins (98 of them fingerprint-guarded), 2 built-in data-pack function fixes, 1 runtime resource repair |
| Targets | Vanilla Minecraft plus 35 optional mods; see [[Compatibility and target versions]] |
| License | GPL-3.0-only, upstream notices retained; source at [github.com/BonsUnleashed/bons-and-furious](https://github.com/BonsUnleashed/bons-and-furious) |
| Issues | [github.com/BonsUnleashed/bons-and-furious/issues](https://github.com/BonsUnleashed/bons-and-furious/issues) |

## Start here

- [[Installation and configuration]] — installing on client and server, the config file, JVM overrides, upgrading from the retired companion mods.
- [[How the patches are applied]] — mixins and the fingerprint guard that applies or skips every switch whole, the switch plumbing, function packs and the resource repair.
- [[All controls]] — one table with every switch, its target, side, kind and a link to its detailed section.
- [[Measurements and caveats]] — how the numbers on this wiki were produced and what they do and do not claim.
- [[Whole-modpack benchmark]] — the pack run with and without the mod: world generation, new-world loading, the same scene's frame rate and tick time, cost.
- [[Troubleshooting and log messages]] — what each log line means and how to bisect a problem.
- [[Version history]] — what each release added, and why the version stays below 1.1.0.

## The controls, by area

| Page | Controls | Highlights |
|---|---:|---|
| [[Minecraft itself]] | 6 | \1; keyframe-animation bone lookup without stream pipelines (−92 % per frame); `/data merge` fast path; client frame pacing |
| [[Structures and world generation]] | 8 | Structurify height-cache retention fix; seven generation-context fixes that stop Distant Horizons / C2ME generation from freezing or crashing the server, the newest for Spawn's zombified-flower search (1.0.19) |
| [[Valkyrien Skies]] | 15 | Ship chunk bookkeeping −87…94 %, physics terrain conversion −65…69 %, collision-check caching, four ship fixes (terrain snapshot order, NaN back-off, weather occlusion, sculk) |
| [[Trackwork model repair]] | — | Five Trackwork wheel/track models repaired at load time (no switch) |
| [[Oculus]] | 9 | \1, phase labels built once |
| [[Embeddium and ImmediatelyFast]] | 6 | \1, serializer lookups without the read lock, layer-prefix comparisons |
| [[Distant Horizons and Ryoamic Lights]] | 5 | Cloud culling scalars, LOD buffer matrix inverses reused within a pass, ignored-dimension matching, chunk-rebuild loops without boxing, block-entity light checks without the lock |
| [[GeckoLib Architectury and Curios]] | 7 | \1, Curios lookups, lazy modifier maps and a fast path for other mods\' capabilities |
| [[AmbientSounds and Presence Footsteps]] | 3 | Terrain-scan bound (phase p95 −88 %), biome regex memo, footstep duplicate tracking |
| [[Mobs animation and AI]] | 15 | \1, Better Combat offhand lookup, Cryptic Foes sound listeners |
| [[Magic guns and space]] | 6 | Ars Nouveau perks/mana, TaCZ synced data, Ice and Fire reference lists, Ad Astra gravity |
| [[Entity Texture Features and Entity Model Features]] | 2 | Sprite texture ids worked out once (−95 % per draw), block-entity type strings built once |
| [[Data pack function fixes]] | 2 | Scorched buried sandcrabs (−92 % script time), Sakes Structures protected check |

The three Living Engineering controls of 1.0.19 moved into Living Engineering 3.0.2 itself in 1.0.20; see [[Living Engineering]].

## What this mod is not

- It is **not a claim that the per-patch numbers add up**. Every number on the control pages measures its named method, phase or reproduction on the historical build it was measured on, and results are not additive. The whole-pack effect is a separate measurement with its own page: [[Whole-modpack benchmark]].
- It is **not a replacement for your optimization stack**. Keep Embeddium, ImmediatelyFast, ModernFix, FerriteCore, Radium and C2ME. Bons adds separately implemented changes to paths that still did unnecessary work in the tested pack, including some inside those optimization mods.
- It is **not version-agnostic**. Every patch is bound to the tested target version listed on its page. Other versions are left untouched with one `WARN` line.
