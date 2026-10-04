# Mobs, animation and AI

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seventeen controls in creature, combat and animation mods. Three of them (`fowlplay_air_targets_loaded_only`, `occult_bed_scan_guard`, and the deliberate RNG detail inside it) change *when* work happens and are called out as such; the rest are exact.

| Key | Target | Side | Since | Result |
|---|---|---|---|---|
| [`fowlplay_flock_vectors`](#fowlplay_flock_vectors) | Fowl Play 1.1.2 flocking headings | BOTH | 1.0.1 | 94–99 % less allocation per heading |
| [`fowlplay_air_targets_loaded_only`](#fowlplay_air_targets_loaded_only) | Fowl Play 1.1.2 `TargetingUtil` | BOTH | 1.0.13 | **3,394 → 18.8 µs** per target search |
| [`butterflies_landing_rule_lookup`](#butterflies_landing_rule_lookup) | Butterflies 7.10.9 `LandingRules` | BOTH | 1.0.13 | 61–69 → 41.5 ns per check |
| [`terramity_animation_entity_guard`](#terramity_animation_entity_guard) | Terramity 0.9.8 animation dispatch | BOTH | 1.0.12 | skips 45 type checks |
| [`goblins_animation_entity_guard`](#goblins_animation_entity_guard) | Goblins Tyranny 1.2.3 animation dispatch | BOTH | 1.0.14 | −64.1 % unrelated tick |
| [`moon_animation_entity_guard`](#moon_animation_entity_guard) | Under the Moon animation dispatch | BOTH | 1.0.14 | −89.2 % unrelated tick |
| [`goblins_cached_disguise_tag`](#goblins_cached_disguise_tag) | Goblins Tyranny 1.2.3 `IsDisguisedProcedure` | BOTH | 1.0.14 | −93.5 %, 176 → 0 B |
| [`alexscaves_magnet_query`](#alexscaves_magnet_query) | Alex's Caves 2.0.2 `MagnetUtil.tickMagnetism` | BOTH | 1.0.2 | one POI query instead of two |
| [`alexscaves_equipment_enumeration`](#alexscaves_equipment_enumeration) | Alex's Caves 2.0.2 `MagnetUtil.isDynamicallyMagnetic` | BOTH | 1.0.8 | 64 → 0 B per call |
| [`occult_bed_scan_guard`](#occult_bed_scan_guard) | Occult Alpha 5 `TendrilsBedProcedure` | BOTH | 1.0.2, 1.0.10 | 3,071 → ~3 block reads per player tick |
| [`crypticfoes_howler_bone_cache`](#crypticfoes_howler_bone_cache) | Cryptic Foes 1.0.4 `ModelHowler` | BOTH | 1.0.2 | animation bones looked up once instead of a part-tree walk per bone per frame |
| [`crypticfoes_sound_listener_invariant`](#crypticfoes_sound_listener_invariant) | Cryptic Foes 1.0.4 sound listeners | BOTH | 1.0.21 | 1,185 → 20 ns per non-bell sound with 3,000 entities |
| [`spawn_sealife_tick`](#spawn_sealife_tick) | Spawn 4.0.7 `SeaLifeDecoBlockEntity.tick` | BOTH | 1.0.3 | 89.8 → 66.2 ns sea bunny |
| [`netherdepths_reuse_enchantment_decode`](#netherdepths_reuse_enchantment_decode) | Nether Depths Upgrade 3.1.5 Hell Strider | BOTH | 1.0.14 | −50.0 % when enchanted |
| [`bettercombat_offhand_lookup`](#bettercombat_offhand_lookup) | Better Combat 1.8.6 `PlayerEntityMixin` | BOTH | 1.0.19 | ~61 → ~6 ns per non-offhand equipment read |
| [`spawn_flyless_particle_check`](#spawn_flyless_particle_check) | Spawn 4.0.7 | BOTH | 1.0.29 | 44.1 → 21.6 ns and 22.4 → 7.5 B per call |
| [`spawn_sealife_waterlogged_memo`](#spawn_sealife_waterlogged_memo) | Spawn 4.0.7 | BOTH | 1.0.30 | 9.6 → 4.7 ns per check |

Alex's Caves' third control, the Teletor generation fix, is on [[Structures and world generation]].

---

### fowlplay_flock_vectors

**Since:** 1.0.1 · **Scripts (1.0.19 and earlier):** `bons_and_furious-GuidedFlocking.js`, `bons_and_furious-LeaderlessFlocking.js`
**Patched:** `aqario.fowlplay.common.entity.ai.brain.behaviour.GuidedFlocking.getHeading` and `LeaderlessFlocking.getHeading`
**Mixins (since 1.0.20):** [`GuidedFlockingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fowlplay/GuidedFlockingMixin.java), [`LeaderlessFlockingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fowlplay/LeaderlessFlockingMixin.java)

**What upstream did.** Both flocking behaviours accumulated a bird's heading through chains of temporary `Vec3` objects, several per neighbour, every AI tick.

**What the patch does.** Accumulates the same arithmetic in primitive doubles, preserving the negate-then-add order, the float reciprocals, the square-root comparison, the getter calls and the six random draws.

**What stays the same.** AI scheduling, flock caps, spawn settings and every returned heading: all 14,000 headings, 42,000 raw double components and 14,000 subsequent RNG states matched the original bytecode.

**Measured.** **680–6,680 → 40 B per heading** for 7, 24 and 64 neighbours (94–99 % less allocation).

---

### fowlplay_air_targets_loaded_only

**Since:** 1.0.13 · **Kind:** deliberate behaviour change · **Script (1.0.19 and earlier):** `furious13-fowlplay.js`
**Patched:** `aqario.fowlplay.common.util.TargetingUtil` (the flight-target search `tryFindAir`)
**Mixin (since 1.0.20):** [`TargetingUtilMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fowlplay/TargetingUtilMixin.java)

**What upstream did.** A flying bird picking a random flight target read the target column (height map plus three block checks) **with chunk loading**. A target outside the loaded area therefore stalled the server thread until that chunk had been generated. In the normal-play spark that motivated this, birds were 8.7 % of the server thread and 4.6 % of it was waiting on chunk generation.

**What the patch does.** A target whose chunk is not already loaded is treated as unusable, so the bird simply retries later. Only the flight-target search changed; the water, ground, perch and non-air searches share the pattern but were not measured as a problem and are unchanged. The patch inserts instructions rather than rewriting the method, so Fowl Play's lambdas are untouched.

**Deliberate difference.** Birds no longer choose flight targets in unloaded chunks. In practice they stay within the loaded area around players, which is where they could be seen anyway.

**Measured (full-pack world A/B).** **3,394 → 18.8 µs per target search**; 400 searches loaded **29 → 0** chunks.

---

### butterflies_landing_rule_lookup

**Since:** 1.0.13 · **Script (1.0.19 and earlier):** `furious13-butterflies.js`
**Patched:** `com.bokmcdok.butterflies.butterfly_data.LandingRules` (`isValidLandingBlock`)
**Mixin (since 1.0.20):** [`LandingRulesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/butterflies/LandingRulesMixin.java)

**What upstream did.** For every block a resting butterfly considered, the landing check walked two `HashSet`s (allowed block tags, then explicit blocks) with iterators.

**What the patch does.** A set lookup for the explicit blocks plus a cached array of the tags, in the same tag-before-block order with the same early returns. Tag membership is still checked against the current block state, so tag reloads remain effective.

**What stays the same.** Same answers: `Block` has identity equality, the constructor never adds null, and the check is an OR of side-effect-free tests. **0 mismatches in 75.4 million checks** (68 species × every block state). Search radius, cadence, candidate positions and landing decisions are unchanged.

**Measured.** 61–69 → **41.5 ns** per check.

---

### terramity_animation_entity_guard

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-terramity.js`
**Patched:** `net.mcreator.terramity.init.EntityAnimationFactory.onEntityTick`
**Mixin (since 1.0.20):** [`TerramityAnimationGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator/TerramityAnimationGuardMixin.java)

**What upstream did.** Terramity's generated animation dispatcher tests **45 entity-type branches** on every non-null living-tick event, for every living entity in the world, even though a class-header audit shows all 45 target classes directly implement GeckoLib's `GeoEntity`. An entity that is not a `GeoEntity` cannot match any branch.

**What the patch does.** For the ordinary Forge `LivingTickEvent`, returns after the original null checks when the entity is not a `GeoEntity`. The complete original body runs for every `GeoEntity` and for custom event subclasses whose entity getter could behave differently.

**What stays the same.** All animation reads, writes, resets and tick timing on eligible entities; no animation-result cache and no reduced frequency. Terramity's license does not permit redistributing its method bodies, so this patch carries only its own inserted code and leaves the unchanged body in the installed class behind an exact fingerprint.

**Measured.** terramity-unrelated 57.34 → 55.10 ns (−3.9 %); the saving per unrelated entity is small here because Terramity's chain is cheap per branch, but it runs for every living entity every tick.

---

### goblins_animation_entity_guard

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-goblin_animation.js`
**Patched:** `goblinstyranny.init.EntityAnimationFactory.onEntityTick`
**Mixin (since 1.0.20):** [`GoblinsAnimationGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator/GoblinsAnimationGuardMixin.java)

The same narrowly qualified non-`GeoEntity` fast return as Terramity's, applied to Goblins Tyranny's dispatcher (28 type branches; all 28 target classes verified to implement `GeoEntity`). Same preservation rules; same restricted-license packaging.

**Measured.** Unrelated entity tick **102.27 → 36.68 ns (−64.1 %)**, 0 B both.

---

### moon_animation_entity_guard

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-moon_animation.js`
**Patched:** `net.mcreator.underthemoon.init.EntityAnimationFactory.onEntityTick` (Under the Moon, tested with the 1.0.5 build)
**Mixin (since 1.0.20):** [`MoonAnimationGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator/MoonAnimationGuardMixin.java)

The same fast return for Under the Moon's dispatcher (22 type branches, all verified `GeoEntity`; 50 classes audited across the two mods).

**Measured.** Unrelated entity tick **338.74 → 36.67 ns (−89.2 %)**, 0 B both.

---

### goblins_cached_disguise_tag

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-disguise.js`
**Patched:** `goblinstyranny.procedures.IsDisguisedProcedure.execute(Event, Entity)`
**Mixin (since 1.0.20):** [`GoblinsDisguiseTagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator/GoblinsDisguiseTagMixin.java)

**What upstream did.** On every non-null living-entity tick the procedure constructed `ResourceLocation("goblins_tyranny:goblins")` and called `TagKey.create`, which builds a candidate `TagKey` and probes the interner, to test a constant tag.

**What the patch does.** Creates the `TagKey` once (deferred to the first eligible execution) and keeps the `EntityType.is(tag)` call on every execution. It does **not** cache whether an entity belongs to the tag, so data-pack tag reloads remain effective. Null guard and disguise/target logic keep their order.

**Measured.** Disguise tag lookup **125.63 → 8.13 ns (−93.5 %), 176 → 0 B**.

---

### alexscaves_magnet_query

**Since:** 1.0.2 · **Script (1.0.19 and earlier):** `bons_and_furious-MagnetUtil.js`
**Patched:** `com.github.alexmodguy.alexscaves.server.entity.util.MagnetUtil.tickMagnetism`
**Mixins (since 1.0.20):** [`MagnetUtilQueryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/MagnetUtilQueryMixin.java), [`LivingEntityJumpingAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/LivingEntityJumpingAccessor.java)

**What upstream did.** Ran **two** nearby-magnet point-of-interest queries per eligible entity per tick, one for attracting and one for repelling magnets.

**What the patch does.** Runs a single traversal and partitions the results in their original order before the unchanged force callbacks and the rest of the tick.

**What stays the same.** Force accumulation order, radius, per-tick response, motion, attachment and world-wide magnet operation; no persistent cache and no biome restriction. 1,772 assertions equal, including 250 raw-bit force/velocity comparisons with the original method.

**With Collections Of Optimizations** (tested 4.4, since 1.0.27). Its option `alexscaves.singleMagnetQuery` makes the same change. While that option is on, this control steps aside; while it is off, this control applies and leaves COO's copy out, so only one copy runs. See [[Compatibility and target versions]]. With both copies (1.0.26 and earlier), Mixin refused COO's wrappers inside this patch and the game crashed on the first magnetism tick.

**Measured.** The magnetism hotspot was about 3.8 % of sampled server-thread busy time in the profile that motivated this; that is a baseline cost, not a measured saving, because the assertion harness measured equivalence rather than time.

---

### alexscaves_equipment_enumeration

**Since:** 1.0.8 · **Script (1.0.19 and earlier):** `furious8-magnet.js`
**Patched:** `MagnetUtil.isDynamicallyMagnetic`
**Mixin (since 1.0.20):** [`MagnetUtilEquipmentMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/MagnetUtilEquipmentMixin.java)

**What upstream did.** Called `EquipmentSlot.values()` for every full equipment scan; that enum method returns a **cloned array** each time.

**What the patch does.** Keeps one private copy and iterates it in the same order.

**What stays the same.** The Magnetizing-effect check, the feet-only branch, every equipment and tag callback and the early-return order; equipment changes and tag reloads take effect immediately.

**Measured.** **64 → 0 B per call** in both cases. Wall time: miss 31.60 → 35.31 ns (regressed in the final sample after improving in three earlier runs), last hit 32.92 → 31.12 ns. The consistent result is the removed array, not a time saving; it is kept because it is exact.

---

### occult_bed_scan_guard

**Since:** 1.0.2, server path revised in 1.0.10 · **Kind:** deliberate behaviour change · **Script (1.0.19 and earlier):** `bons_and_furious-TendrilsBedProcedure.js`
**Patched:** `occult.procedures.TendrilsBedProcedure.execute` (Occult 1.0.0 Alpha 5)
**Mixin (since 1.0.20):** [`TendrilsBedProcedureMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/occult/TendrilsBedProcedureMixin.java)

**What upstream did.** On **every player tick, on the client as well as the server**, the procedure scanned the 3,071 positions of a 19×19×19 sphere around the player and read each block through `LevelAccessor.getBlockState`. On the server that read loads, and if necessary generates, any chunk that is not ready, so a player standing next to unfinished terrain parked the server thread until the chunk had been generated. A normal-play spark caught the server path parked in chunk generation for **152 s of a 12.8-minute profile** (100 % of one minute, 92 % of the next).

**What the patch does.**
- Since 1.0.2: returns before the scan unless the level is a `ServerLevel` (the client scan was pure waste), and references vanilla's `minecraft:beds` tag directly instead of allocating a tag identifier per position.
- Since 1.0.10: takes the procedure's independent `Math.random() < 0.001` draw **before** reading anything, and reads the block through `ServerChunkCache.getChunkNow`, skipping a position whose chunk is not already loaded instead of loading or generating it.

**What stays the same.** A position still spawns Tendrils when it holds a bed, its block light is 6 or less and its 1-in-1,000 draw succeeds, with the same spawn reason, position and zero motion, so the chance per dark bed block per tick is unchanged; tag membership still follows reloads.

**Deliberate differences (1.0.10).** `Math.random()` is drawn for every position of the sphere (about 3,071 draws per player tick instead of one per dark bed block; `Math.random` is the JVM-wide generator, not a world or entity random, so nothing else's sequence changes), and a position in a chunk that is not loaded is skipped for that tick instead of forcing the chunk to load.

**Measured.** 1.0.2: removes all 3,071 block reads per client invocation; across 96 server scenarios the original and patched code produced identical ordered queries, spawns, RNG draws and motion (579 assertions). 1.0.10: server block reads fall from **3,071 to about 3 per player tick**, and no chunk is ever loaded by the scan.

---

### crypticfoes_howler_bone_cache

**Since:** 1.0.2 · **Script (1.0.19 and earlier):** `bons_and_furious-ModelHowler.js`
**Patched:** `com.min01.crypticfoes.entity.model.ModelHowler` (descendant lookup override)
**Mixin (since 1.0.20):** [`ModelHowlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crypticfoes/ModelHowlerMixin.java)

**What upstream did.** Resolved animation bones by walking the model's part tree by name for every animated part on every frame.

**What the patch does.** Overrides the descendant lookup with a per-model cache of successful and missing lookups (capped at 256 names) that delegates to the original method on first use; newly baked models start empty.

**What stays the same.** Root behaviour and first-match ordering where bone names repeat; geometry, animation definitions, rendering and `setupAnim` bodies are byte-identical. Identical poses across all 12 animations, 10 timestamps and 3 weights (10,136 assertions).

**Measured.** No timing benchmark was run; this entry is justified by the removed per-frame tree walks and verified by pose equality only.

---

### crypticfoes_sound_listener_invariant

**Since:** 1.0.21 · **Side:** BOTH · **Mixin:** [`SoundListenerScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crypticfoes/SoundListenerScanMixin.java) · **Helper:** [`bons.furious.patch.crypticfoes.EntityScan`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/crypticfoes/EntityScan.java)
**Patched:** `com.min01.crypticfoes.event.EventHandlerForge.onPlayLevelSoundAtPosition` and `onPlayLevelSoundAtEntity`

**What upstream did.** Cryptic Foes wakes sleeping Howlers when a bell rings or a goat horn sounds nearby. Its two sound listeners run for every sound played in a level, walk every entity of that level and test the sound again for each entity, although the sound does not depend on the entity.

**What the patch does.** Wraps the entity walk so that the first entity is handed over unchanged and, before the second, the entity-independent sound test is evaluated once: when it is false every later iteration would only skip, so the walk ends there; bell and goat-horn sounds walk every entity exactly as before. The entities are passed through untyped, so Cryptic Foes' own cast happens where it always did. Cryptic Foes is All Rights Reserved, so the mixin carries only the wrapper; its code stays in the installed class.

**What stays the same.** Which Howlers wake and every exception: 3,000 randomized cases (empty levels, null sounds, sleeping Howlers in and out of range) agreed with the original, and the 1.0.21 client run played a bell and a stone sound through both listeners.

**Measured.** 1,185 → 20 ns for a non-bell sound with 3,000 entities in the model. The listener was 0.21 % of the server thread in a profile.

---

### spawn_sealife_tick

**Since:** 1.0.3 · **Script (1.0.19 and earlier):** `furious3-SeaLifeDecoBlockEntity.js`
**Patched:** `com.ninni.spawn.server.block.entity.SeaLifeDecoBlockEntity.tick` (Spawn 4.0.7-1.20.1)
**Mixin (since 1.0.20):** [`SeaLifeDecoTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn/SeaLifeDecoTickMixin.java)

**What upstream did.** Spawn's sea-star, sea-urchin and sea-bunny decoration block entities created a **new `java.util.Random` seeded from the block position on every tick** just to draw one interval, and routed movement through boxed helper calls.

**What the patch does.** Computes the same first-draw arithmetic of `java.util.Random` (including its rejection sampling) directly for the three known classes and passes the two movement floats primitively. Unknown subclasses keep the original fresh `Random` and virtual call.

**What stays the same.** Public movement and target-vector behaviour, world RNG calls, tick cadence and interpolation; 1,000,032 seeded interval comparisons and 192,000 paired tick steps identical by raw bits.

**Measured.** Sea star tick 38.0 → 33.6 ns, sea urchin 42.1 → 40.6 ns, sea bunny **89.8 → 66.2 ns** and 80.1 → 24.1 B per tick.

---

### netherdepths_reuse_enchantment_decode

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-strider.js`
**Patched:** `com.scouter.netherdepthsupgrade.events.ForgeEvents.lavaMovementSpeed` (Nether Depths Upgrade 3.1.5-1.20)
**Mixin (since 1.0.20):** [`ForgeEventsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherdepths/ForgeEventsMixin.java)

**What upstream did.** The lava-movement callback decoded the feet item's enchantment map to test for Hell Strider and, when present, fetched the same equipped stack and **decoded the map again** to read the level.

**What the patch does.** Reuses the first method-local decoded map for the level lookup for ordinary player classes. Custom player subclasses keep the second equipment read and decode; the native fixture includes Better Combat and Vivecraft equipment hooks, and a stateful subclass that changes boots between the reads still performs both reads and uses the second result.

**What stays the same.** Both tick phases, the present/absent distinction including a stored level of zero, exact motion arithmetic, fluid reads, coordinate casts and movement setters; no enchantment data persists between callbacks.

**Measured.** Hell Strider present **1,116.26 → 557.63 ns (−50.0 %), 1,144 → 632 B**; the no-enchantment case keeps its 216 B and showed no regression in the longer run.

---

### bettercombat_offhand_lookup

**Since:** 1.0.19 · **Script (1.0.19 and earlier):** `furious19-bettercombat-PlayerEntityMixin.js` (exact fingerprint)
**Patched:** `net.bettercombat.mixin.PlayerEntityMixin`, Better Combat's HEAD hook on `Player.getItemBySlot` (Better Combat 1.8.6+1.20.1-forge)
**Mixin (since 1.0.20):** [`OffhandLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bettercombat/OffhandLookupMixin.java)

**What upstream did.** Better Combat hides the offhand item while a two-handed weapon is held. Its hook runs on *every* `Player.getItemBySlot` call, for every slot, and looks up the weapon attributes of both hands first (registry key, map lookup and, for items with NBT, a JSON parse); only then does it check whether the slot is the offhand, the only slot it ever changes.

**What the patch does.** The hook returns at once for every slot other than the offhand. The offhand path is untouched.

**What stays the same.** Every equipment read. In the fixture a player holding a two-handed weapon with a shield in the offhand, and one holding a one-handed weapon, read every slot the same with the switch on and off: the shield still hidden behind the two-handed weapon, still visible behind the one-handed one.

**Measured.** Native full-pack server fixture, 2026-09-28: a non-offhand `getItemBySlot` call took about **6 ns with the switch on and about 61 ns off** (10 million calls each). In the 1.0.19 requalification run (2026-09-29) the non-offhand read took 5.1 ns and the untouched offhand path 47.6 ns. Equipment reads happen on every render and tick path that inspects a player's gear, so this is a small constant saving many times per tick, not a frame-time figure.

---

### spawn_flyless_particle_check

**Since:** 1.0.29 · **Target:** Spawn 4.0.7 · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`FlyDataIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_flies/FlyDataIdleMixin.java)

**Spawn's fly check skips entities without flies between its rolls.** Spawn runs its fly-particle check for every living entity every tick. For an entity without flies it only asks whether the entity is in water or a bubble column (a block read, which Valkyrien Skies wraps) and whether it is on fire, and on every hundredth tick draws one random number for a sound that can never play. The switch asks the tick first and makes the same two checks and the same draw only on those ticks. Same random numbers, no particles or sounds either way. Entities with flies, entity classes with their own water or fire checks or their own water update, and entities whose Forge data tag does not exist yet (Create's fire-immunity check creates it) run Spawn's code unchanged.

**Measured:** offline on the real classes (with Create's fire-immunity hook) 44.1 -> 21.6 ns and 22.4 -> 7.5 B per call (an earlier run: 53.5 -> 25.0 ns); 400,000 calls identical (1.6 million checks), the entity's saved Forge data identical over 150 ticks in and out of water. 13 of the pack's 1,404 mob classes keep Spawn's code because of their own water update. In-game JFR before: Spawn's check was 0.6-1.7% of the integrated server thread (Bons and Furious 1.0.26).


---

### spawn_sealife_waterlogged_memo

**Since:** 1.0.30 · **Target:** Spawn 4.0.7 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`SeaLifeWaterloggedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/state_memo/SeaLifeWaterloggedMixin.java)

**Spawn: sea-life decorations remember whether their block state is waterlogged.** Spawn's sea bunnies, sea stars, sea urchins and other sea-life decorations tick on both sides for every decoration in loaded chunks, and each tick first asks whether the block state is waterlogged (with FerriteCore a hash lookup of the state's properties). The answer is now remembered per block state, as for Particular's chests above (one shared table), and is always the very value the state gives. The rest of the tick is unchanged; spawn_sealife_tick's changes still apply. What else the tick costs is the read of each decoration's own target position, which any exact version must keep.

**Idea:** our own (found in our own 1.0.26 profile: Spawn's sea-life ticker, 0.25-0.65% of the client main thread, 0.04-0.22% of it this check).

**Measured:** offline on the real classes with FerriteCore's state map: 9.6 -> 4.7 ns per check (2.1x), 257 -> 240 ns with other block-state work in between (1.07x), no allocation; the same exactness run as [`particular_chest_waterlogged_memo`](Libraries-recipes-and-menus#particular_chest_waterlogged_memo).
