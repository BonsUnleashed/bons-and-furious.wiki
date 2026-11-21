# Relics

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Relics 0.8.0.13** (mod id `relics`): the player capability answers other mods' capability queries without building a `LazyOptional`, and the fluid-walk check is skipped where none of its cells holds a fluid. Since 1.0.49 a gameplay fix that ships switched off caps the speed of its death and life essences: one that has not hit after about 20 seconds overshoots its target and speeds up without limit, and with the cap it reaches its target and stops there. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`relics_essence_speed_cap`](#relics_essence_speed_cap) | Relics 0.8.0.13 | BOTH | 1.0.49 | change |
| [`relics_fluid_walk_scan`](#relics_fluid_walk_scan) | Relics 1.20.1-0.8.0.13 | BOTH | 1.0.30 | opt |
| [`relics_foreign_capability_fast_path`](#relics_foreign_capability_fast_path) | Relics 1.20.1-0.8.0.13 | BOTH | 1.0.26 | opt |

---

### relics_foreign_capability_fast_path

**Since:** 1.0.26 · **Target:** Relics 1.20.1-0.8.0.13 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ForeignCapabilityFastPathMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/relics/ForeignCapabilityFastPathMixin.java)

Relics attaches a capability to every player, and Forge asks it about every capability any mod queries on a player (Tinkers' Construct does so for each HUD overlay every frame). For each such question it built a LazyOptional with its lock and listener set (128 bytes) that Forge then discarded, answering with the shared empty LazyOptional. A query for any other capability now gets that same empty LazyOptional at once; queries for Relics' own capability run unchanged.

**Measured:** offline on Relics' own class, every other capability returned the identical object, Relics' own capability behaved as before; 128 -> 0 bytes and 17 -> 2 ns per query. 1.5-2.9 MB/s of render-thread allocation before.

---

### relics_fluid_walk_scan

**Since:** 1.0.30 · **Target:** Relics 1.20.1-0.8.0.13 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`RelicsFluidWalkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fluidwalk_c2/RelicsFluidWalkMixin.java)

**Relics: the fluid-walk check is skipped where none of its cells holds a fluid.** Relics checks, for every mob that moves without rising, whether it stands on a fluid it can walk over (for the Aqua and Magma Walker relics). Each check built 13 small arrays and 12 block positions, about 0.75 KB of garbage, even with no fluid anywhere near, which is most of the time. A small check now reads the same 12 cells first, in the same order, without garbage: when none of them holds a fluid, Relics' answer is already known (the movement stays as it is, no event) and its check is skipped. Near a fluid, or when the cells reach into the next chunk, Relics' own check runs as before. None of Relics' code is copied. (Near a fluid the cells are read twice, so the profiler's "getChunk" counter, counted only while /debug or /perf runs, shows 12 more lookups there.)

**Measured:** offline on the transformed Entity, 1.5 million checks with identical results, events, mob state and chunk bookkeeping; dry ground 111 -> 67 ns and 736 -> 0 bytes per check, unchanged near fluids and on chunk edges. Before, the check was 1.9% of the server thread's allocation in our pack.

---

### relics_essence_speed_cap

**Since:** 1.0.49 · **Target:** Relics 0.8.0.13 · **Side:** BOTH · **Kind:** change

**Mixin:** [`EssenceArcSpeedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/relics_c49/EssenceArcSpeedMixin.java)

**Relics' death and life essences stop speeding up.** The essences of Relics' Holy Locket and friends fly towards their target faster the farther away it is and the older they get. One that has not hit after about 20 seconds overshoots its target, then overshoots further on every tick and speeds up without limit, checking ever longer paths through the world for a hit (that used to crash the game; the crash itself is already fixed by vanilla_entity_section_x_overflow).

**Gameplay fix** (off by default): with the switch on, an essence never moves faster than the cap and never past its target, so it reaches it and stops there. Until an essence reaches the cap it flies exactly as before. Turn it on on the server and on every client alike.

**Value:** blocks per tick, default 4.0 (COO's default), range 0.1-64.0

**Idea:** Collections Of Optimizations (relics.clampEssenceSpeed, relics.essenceMaxSpeed), idea text only

With Collections Of Optimizations: COO's MixinEssenceArcSpeed makes the same change; whenever COO's own mixin plugin applies it this switch steps aside, otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Relics 0.8.0.13 (Core Ultra 9 285K): 4,000 random launches flew the same path and hit on the same tick with the switch on and off until a step reached the cap; an essence chasing a target that flees and is never hit ran away to 10^16 blocks per tick without the switch and kept up at the cap with it (caps 4 and 2 tried).

**Ships switched off.** Set the key to `true` to use it.
