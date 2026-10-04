# GeckoLib, Architectury and Curios

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twelve controls in three libraries that dozens of other mods call every tick or every frame: **GeckoLib 4.8.4** (animation), **Architectury API 9.2.14** (event dispatch) and **Curios API 5.14.1+1.20.1** (equipment slots). Because these are shared, a small saving per call is multiplied by every mod that uses them.

| Key | Target | Side | Since | Result |
|---|---|---|---|---|
| [`architectury_event_dispatch`](#architectury_event_dispatch) | Architectury `EventFactory.invokeMethod` | BOTH | 1.0.2 | **19× faster** dispatch |
| [`geckolib_primitive_easing`](#geckolib_primitive_easing) | GeckoLib `EasingType` | BOTH | 1.0.6 | −49.6 % mixed easing |
| [`geckolib_keyframe_locals`](#geckolib_keyframe_locals) | GeckoLib `AnimationController.getAnimationPointAtTick` | BOTH | 1.0.8 | 120 → 88 B per call |
| [`geckolib_animation_hashes`](#geckolib_animation_hashes) | GeckoLib `RawAnimation.hashCode`, `Keyframe.hashCode` | BOTH | 1.0.8 | 80 → 0 B keyframe hash |
| [`curios_slot_map_lookup`](#curios_slot_map_lookup) | Curios `CuriosEntityManager.getEntitySlots` | BOTH | 1.0.6 | 12.76 → 10.16 ns |
| [`curios_lazy_modifier_map`](#curios_lazy_modifier_map) | Curios `CurioInventoryWrapper.clearCachedSlotModifiers` | BOTH | 1.0.8 | 392 → 0 B when idle |
| [`curios_foreign_capability_fast_path`](#curios_foreign_capability_fast_path) | Curios `CurioInventoryCapability$Provider.getCapability` | BOTH | 1.0.21 | other capabilities skip the slot lookup |
| [`curios_slotless_tick_skip`](#curios_slotless_tick_skip) | Curios API 5.14.1+1.20.1 | BOTH | 1.0.28 | 409 → 9 ns per tick handler call with 25 capability providers |
| [`geckolib_bone_queue_reuse`](#geckolib_bone_queue_reuse) | GeckoLib 4.8.4 | BOTH | 1.0.28 | 855 → 552 ns and 6,920 → 40 B per 20-bone controller per frame |
| [`geckolib_quad_vectors`](#geckolib_quad_vectors) | GeckoLib 4.8.4 | CLIENT | 1.0.28 | 128 → 0 B per quad |
| [`curios_tag_predicate_keys`](#curios_tag_predicate_keys) | Curios API 5.14.1+1.20.1 | BOTH | 1.0.30 | 161 → 41 ns and 96 → 0 bytes per slot tag test |
| [`curios_thread_safe_caches`](#curios_thread_safe_caches) | Curios API 5.14.1+1.20.1 | BOTH | 1.0.30 | fix: 11,439 errors with 8 threads before, none after |

Structure Gel API is also a shared library, but its one entry is a generation fix and lives on [[Structures and world generation]].

---

### architectury_event_dispatch

**Since:** 1.0.2 · **Script (1.0.19 and earlier):** `bons_and_furious-EventFactory.js`
**Patched:** `dev.architectury.event.EventFactory.invokeMethod`
**Mixin (since 1.0.20):** [`EventFactoryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/architectury/EventFactoryMixin.java)

**What upstream did.** Architectury dispatches every listener call through `MethodHandles.lookup().unreflect(method).bindTo(listener).invokeWithArguments(args)` — re-resolving a `MethodHandle` for **every listener on every event**, with no cache. In the reference pack the server tick alone fires this about 73,000 times per second (34 dimensions × 54 `LevelTick` subscribers × 2 phases × 20 tps), and Spark attributed 4.9–10.5 % of server-thread time to this dispatch.

**What the patch does.** Calls `method.invoke(listener, args)` directly. `Method.invoke`'s cached accessor makes the call fast on Java 17/21 without any handle cache of its own. `InvocationTargetException` is unwrapped so the listener's own exception is rethrown unchanged.

**What stays the same.** Listener order, arguments and exception behaviour are identical.

**With Collections Of Optimizations** (tested 4.4, since 1.0.27). Its option `architectury.directEventDispatch` makes the same change. While that option is on, this control steps aside; while it is off, this control applies and leaves COO's copy out, so only one copy runs. See [[Compatibility and target versions]].

**Measured.** **649 → 34 ns per invocation (19×)** in a 2,000,000-call JDK 17 harness. After installation, the client render-thread share of Architectury dispatch measured 0.39 %.

---

### geckolib_primitive_easing

**Since:** 1.0.6 · **Script (1.0.19 and earlier):** `furious6-EasingType.js` · **Helper:** [`agentcraft.pure.AcGeckoPrimitive`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/pure/AcGeckoPrimitive.java) (an empty marker interface)
**Patched:** `software.bernie.geckolib.core.animation.EasingType` (`apply`, the composition factories and GeckoLib's 29 own easing lambdas)
**Mixin (since 1.0.20):** [`EasingTypeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/EasingTypeMixin.java)

**What upstream did.** Easing functions are composed and evaluated through boxed `Double` dispatch (`Double2DoubleFunction` used as a generic function) at eight call sites, so every keyframe evaluation of a non-linear easing boxes and unboxes several times.

**What the patch does.** Marks GeckoLib's own 29 lambda factories with the marker interface and calls the primitive `get(double)` for those. Custom easing functions supplied by other mods are not marked and keep the boxed dispatch.

**What stays the same.** Null and map-absence behaviour, dynamic arguments, endpoint casts and every easing formula. 8,000,000 float-component comparisons were equal with JOML FMA both off and on.

**With Collections Of Optimizations** (tested 4.4, since 1.0.27). Its option `geckolib.primitiveEasing` makes the same change. While that option is on, this control steps aside; while it is off, this control applies and leaves COO's copy out, so only one copy runs. See [[Compatibility and target versions]]. COO applies its copy on the client only.

**Measured.** Mixed easing types **67.35 → 33.92 ns (−49.6 %)** and 135.76 → 58.67 B per evaluation; simple linear easing approximately neutral.

---

### geckolib_keyframe_locals

**Since:** 1.0.8 · **Script (1.0.19 and earlier):** `furious8-keyframe.js`
**Patched:** `software.bernie.geckolib.core.animation.AnimationController.getAnimationPointAtTick`
**Mixin (since 1.0.20):** [`AnimationControllerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/AnimationControllerMixin.java)

**What upstream did.** Called a private helper that created a `KeyframeLocation` object only to unpack it immediately.

**What the patch does.** Performs the same search at the call site and keeps the frame and time in locals.

**What stays the same.** Iterator traversal, sum order, the strict boundary, the last-frame fallback, the evaluation order of dynamic expressions and the resulting `AnimationPoint`. 169,933 comparisons with the installed method were equal (frame identity, output values, signed zero, canonical NaN) plus native boundary, NaN and infinity cases.

**Measured.** 29.54 → 25.90 ns and **120 → 88 B per call**.

---

### geckolib_animation_hashes

**Since:** 1.0.8 · **Scripts (1.0.19 and earlier):** `furious8-rawhash.js`, `furious8-framehash.js`
**Patched:** `software.bernie.geckolib.core.animation.RawAnimation.hashCode` and `software.bernie.geckolib.core.keyframe.Keyframe.hashCode`
**Mixins (since 1.0.20):** [`KeyframeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/KeyframeMixin.java), [`RawAnimationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/RawAnimationMixin.java)

**What upstream did.** `RawAnimation.hashCode` used `Objects.hash(list)`, which allocates a one-element varargs array; `Keyframe.hashCode` built a five-element array and boxed its `double` length.

**What the patch does.** Computes the identical 31-based hash directly with `Objects.hashCode` and `Double.hashCode`.

**What stays the same.** Hash values, collisions and hash-based equality; fields are captured before user-defined hash callbacks run, in the original order. 233,363 comparisons were equal (random and exceptional lengths, null fields, live list mutations, callback counts).

**Measured.** Keyframe hash **18.97 → 10.47 ns and 80 → 0 B**; RawAnimation hash warm 18.44 → 19.16 ns with 64 → 64 B (the warm JIT already removes its array), interpreted 80 → 56 B and Keyframe 96 → 32 B.

---

### curios_slot_map_lookup

**Since:** 1.0.6 · **Script (1.0.19 and earlier):** `furious6-CuriosEntityManager.js`
**Patched:** `top.theillusivec4.curios.common.data.CuriosEntityManager.getEntitySlots`
**Mixin (since 1.0.20):** [`CuriosEntityManagerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios/CuriosEntityManagerMixin.java)

**What upstream did.** Probed the immutable entity-slot map twice (`containsKey`, then `get`).

**What the patch does.** A single `get` for `ImmutableMap` instances, returning the same map or the same empty map; any other map implementation keeps the original two-probe path.

**What stays the same.** Exact returned map identity, missing and null keys, API routes, reload and synchronisation.

**Measured.** Successful lookup with 96 entries: 12.76 → 10.16 ns on the client; the server case was neutral because the JIT already removed the second probe; zero allocation both ways.

---

### curios_lazy_modifier_map

**Since:** 1.0.8 · **Script (1.0.19 and earlier):** `furious8-curios.js`
**Patched:** `top.theillusivec4.curios.common.capability.CurioInventoryCapability$CurioInventoryWrapper.clearCachedSlotModifiers`
**Mixin (since 1.0.20):** [`CurioInventoryWrapperMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios/CurioInventoryWrapperMixin.java)

**What upstream did.** Constructed a Guava `HashMultimap` with its bookkeeping and view wrappers even when no slot attribute would be added, on every call.

**What the patch does.** Collects slot modifiers lazily in the same underlying Guava-created `HashMap`/`HashSet`s (expected sizes 12/2) and skips the final traversal when nothing was accumulated.

**What stays the same.** Every inventory traversal, attribute event, removal callback and ordering; nothing is cached across calls. 280,852 additional comparisons against Guava covered collisions, duplicates, nulls and iteration order.

**Measured.** No cached modifiers **64.88 → 20.52 ns and 392 → 0 B**; cached modifiers with empty items 219.05 → 178.37 ns and 392 → 0 B; actual slot-modifier removal 7,820.68 → 7,288.03 ns and 24,904 → 24,040 B.

---

### curios_foreign_capability_fast_path

**Since:** 1.0.21 · **Side:** BOTH · **Mixin:** [`ForeignCapabilityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios/ForeignCapabilityMixin.java)
**Patched:** `top.theillusivec4.curios.common.capability.CurioInventoryCapability$Provider.getCapability`

**What upstream did.** Curios attaches its capability provider to living entities, and Forge asks that provider about every capability anyone queries on such an entity. The provider looked up the entity's slot map first and only then checked whether the query was for the Curios inventory at all, so every other mod's capability query paid a slot-map lookup.

**What the patch does.** Returns `LazyOptional.empty()` at once for any capability other than the Curios inventory. That is the same empty singleton the original returns for such a query on both of its paths. Curios inventory queries run unchanged; the method body is otherwise Curios' own (LGPL-3.0).

**What stays the same.** The object returned for every capability: in the 1.0.21 client run the providers of the client player and of the server player returned the same object as the original logic for all 159 registered capabilities and for a null capability.

**Measured.** The slot-map lookup no longer runs for foreign queries; it was 0.25 % of the server thread and 0.09 % of the client render thread in profiles.

---

### curios_slotless_tick_skip

**Since:** 1.0.28 · **Target:** Curios API 5.14.1+1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CuriosEventHandlerSlotlessMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios/CuriosEventHandlerSlotlessMixin.java), [`CapabilityProviderCuriosAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios/CapabilityProviderCuriosAccessor.java), [`LivingEntityCuriosStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios/LivingEntityCuriosStateMixin.java)

**Curios tick skips the lookup on entities without slots.** Curios' tick handler runs for every living entity every tick and starts by looking up the Curios inventory: a walk over all of the entity's capability providers. For an entity type no datapack gives slots to (animals, fish, villagers, most modded mobs) Curios' own provider answers empty and the walk finds nothing. Once that walk has come back empty on an entity, the answer is reused while the type still has no slots and the entity keeps the same, valid capabilities. An entity on which another mod answers the inventory is never skipped, and a datapack reload that adds slots is seen at once.

**Measured:** 409 -> 9 ns per tick handler call with 25 capability providers, 16 -> 9 ns with Curios' provider alone, on real classes; 317,976 checks identical.


---

### geckolib_bone_queue_reuse

**Since:** 1.0.28 · **Target:** GeckoLib 4.8.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`AnimationControllerQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/AnimationControllerQueueMixin.java)

**GeckoLib animation queues reused per bone.** Every rendered frame, every playing GeckoLib animation controller rebuilt its bone-queue map with a new record and nine new queue lists per bone: ten objects per bone per controller per frame. The map now receives the same clear and put calls in the same order, and a bone keeps its record from the previous frame with its queues emptied, which equals the new record GeckoLib would have made. Same keys, same layout, same iteration order.

**Measured:** 855 ns and 6,920 B -> 552 ns and 40 B per 20-bone controller per frame on real classes; 5,275,383 checks identical (with the vertex switch below).


---

### geckolib_quad_vectors

**Since:** 1.0.28 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeoRendererQuadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/GeoRendererQuadMixin.java)

**GeckoLib quads without a new vector per vertex.** Every GeckoLib entity, block, item and armour renderer transformed each vertex through a new vector. In play the JIT does not remove it (review-8 profile: 69 MB in 38 seconds, 0.9% of the render thread's time). On the render thread the vertex is now transformed in one reused vector with the same matrix call, so the same floats reach the vertex call. Other threads, and renderers that override the method, keep GeckoLib's code.

**Measured:** 128 -> 0 B per quad on real classes; 5,275,383 checks identical (with the queue switch above).


---

### curios_tag_predicate_keys

**Since:** 1.0.30 · **Target:** Curios API 5.14.1+1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TagPredicateKeysMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios_tooltip/TagPredicateKeysMixin.java)

**Curios slot tag keys kept.** Curios checks whether an item fits a slot with its built-in "curios:tag" test, which builds two resource locations and looks up two tag keys every time it runs. Every item tooltip runs it once per slot type of the player (14 here), and JEI's search index asks for the tooltip of every item when you join a world. Now the two tag keys are made once per slot id and kept; they are the very keys the test would build, and the item checks run as before, so every answer is the same. Slot ids that are not plain lowercase paths still build their keys every time, exactly as before.

**Idea:** found in our own join profile (Curios' tooltip handler was 12% of JEI's index build); no outside mod

**Measured:** offline on Curios' own classes, 188,081 checks identical (82,040 answers, 23,445 exceptions, 8 threads, tag reloads); the test took 161 -> 41 ns and 96 -> 0 bytes per call, one item tooltip's slot checks 2.7 -> 1.1 us.


---

### curios_thread_safe_caches

**Since:** 1.0.30 · **Target:** Curios API 5.14.1+1.20.1 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`SlotAttributeMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios_c2/SlotAttributeMapMixin.java), [`SlotUuidMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/curios_c2/SlotUuidMapMixin.java)

**Curios: the shared slot-attribute and slot-UUID caches can no longer be corrupted by two threads.** Curios keeps two plain hash maps, one object per slot type (the slot's attribute) and one UUID per slot, filled by whichever thread asks first. In single player the client asks while drawing item tooltips and the built-in server asks while equipment changes, so both threads can fill the same map at once. That can throw an error out of the middle of a tooltip or an equipment update, or lose an entry so that one slot type ends up with two attribute objects (bonuses added under one and removed under the other). Each map has a single method that reads and fills it; that method now runs under its own lock. The maps, the order of their calls and every answer stay exactly the same for a single thread, including unusual slot names, so nothing changes except that two threads take turns.

**Measured:** offline on Curios' own classes, 8 threads filling the caches together (300 rounds) gave 11,439 errors and 183 slot types with two attribute objects before the fix and none after; 17,179 single-thread checks identical (classes, names, UUIDs, which calls create a new object, map order).
