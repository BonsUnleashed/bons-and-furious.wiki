# GeckoLib

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twelve controls for **GeckoLib 4.8.4** (mod id `geckolib`): easing computed with primitive numbers, keyframe selection and animation hashes without temporary objects, animation queues reused per bone and, on the client, quads drawn without a new vector per vertex. Since 1.0.45, on the client, a model's constant model, texture and animation locations are built once, and Molang values that cannot be numbers no longer throw an exception first. GeckoLib is a shared library, so a saving per call is multiplied by every mod that uses it. Since 1.0.49, on the client, GeckoLib models made with MCreator keep the texture location built for each texture name instead of building it again every frame, and baked models find a bone by name from an index instead of searching the whole bone tree. Since 1.1.3, on the client, a model's quads are written whole while a shader pack is on, and the texture name of armour on GeckoLib mobs is kept instead of being built again every frame. A trade-off that ships switched off lets small distant mobs re-pose once per tick, so their animated parts move 20 times a second instead of every frame. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`geckolib_animation_hashes`](#geckolib_animation_hashes) | GeckoLib 4.8.4 | BOTH | 1.0.8 | opt | 80 → 0 B keyframe hash |
| [`geckolib_armor_texture_path`](#geckolib_armor_texture_path) | GeckoLib 4.8.4 | CLIENT | 1.1.3 | opt | 378 → 51 ns per texture question |
| [`geckolib_bone_lookup_memo`](#geckolib_bone_lookup_memo) | GeckoLib 4.8.4 | CLIENT | 1.0.49 | opt | 268 → 13 ns per bone lookup in a 30-bone model |
| [`geckolib_bone_queue_reuse`](#geckolib_bone_queue_reuse) | GeckoLib 4.8.4 | BOTH | 1.0.28 | opt | 855 → 552 ns and 6,920 → 40 B per 20-bone controller per frame |
| [`geckolib_constant_resource_reuse`](#geckolib_constant_resource_reuse) | GeckoLib 4.8.4 | CLIENT | 1.0.45 | opt | 24-33 → 15-16 ns and 24 → 0 B per call |
| [`geckolib_distant_pose_hold`](#geckolib_distant_pose_hold) | GeckoLib 4.8.4 | CLIENT | 1.0.49 | change | 5,437 ns and 17,272 B → 106 ns and 0 B per held frame (30 bones) |
| [`geckolib_keyframe_locals`](#geckolib_keyframe_locals) | GeckoLib 4.8.4 | BOTH | 1.0.8 | opt | 120 → 88 B per call |
| [`geckolib_primitive_easing`](#geckolib_primitive_easing) | GeckoLib 4.8.4 | BOTH | 1.0.6 | opt | −49.6 % mixed easing |
| [`geckolib_quad_direct`](#geckolib_quad_direct) | GeckoLib 4.8.4 with Oculus 1.8.0 and Embeddium 0.3.31 | CLIENT | 1.1.3 | opt | 110 → 70 ns per quad |
| [`geckolib_quad_vectors`](#geckolib_quad_vectors) | GeckoLib 4.8.4 | CLIENT | 1.0.28 | opt | 128 → 0 B per quad |
| [`geckolib_texture_template_memo`](#geckolib_texture_template_memo) | GeckoLib 4.8.4 | CLIENT | 1.0.49 | opt | 213.5 → 80.0 ns and 144 → 24 B per call on JDK 21 |
| [`molang_number_precheck`](#molang_number_precheck) | GeckoLib 4.8.4 | CLIENT | 1.0.45 | opt | 9,901 → 7,665 ns per text keyframe value |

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

### geckolib_bone_queue_reuse

**Since:** 1.0.28 · **Target:** GeckoLib 4.8.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`AnimationControllerQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/AnimationControllerQueueMixin.java)

**GeckoLib animation queues reused per bone.** Every rendered frame, every playing GeckoLib animation controller rebuilt its bone-queue map with a new record and nine new queue lists per bone: ten objects per bone per controller per frame. The map now receives the same clear and put calls in the same order, and a bone keeps its record from the previous frame with its queues emptied, which equals the new record GeckoLib would have made. Same keys, same layout, same iteration order.

**Measured:** 855 ns and 6,920 B -> 552 ns and 40 B per 20-bone controller per frame on real classes; 5,275,383 checks identical (with the vertex switch below).

---

### geckolib_quad_vectors

**Since:** 1.0.28 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeoRendererQuadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib/GeoRendererQuadMixin.java)

**GeckoLib quads without a new vector per vertex.** Every GeckoLib entity, block, item and armour renderer transformed each vertex through a new vector. In play the JIT does not remove it (review-8 profile: 69 MB in 38 seconds, 0.9% of the render thread's time). On the render thread the vertex is now transformed in one reused vector with the same matrix call, so the same floats reach the vertex call. Other threads, and renderers that override the method, keep GeckoLib's code. With Collections Of Optimizations: COO's geckolib.reuseRenderVectors makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 128 -> 0 B per quad on real classes; 5,275,383 checks identical (with the queue switch above).

---

### geckolib_constant_resource_reuse

**Since:** 1.0.45 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeoModelConstantResourceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_constant_resources/GeoModelConstantResourceMixin.java)

**GeckoLib: a model's constant model, texture and animation file location is built once.** GeckoLib asks every mob's model for its model and texture file every frame (again for glowing layers and the shader shadow pass) and for its animation file when an animation is looked up. Most models of this pack (MCreator's template and others) answer with a new resource location made of two fixed strings, so every frame built, checked and interned the same location again. For such a getter, proven once per model class from its own bytecode (607 model, 202 texture and 618 animation getters here), the location from the first call is handed out again; every other getter (a texture that follows the mob's variant, for example) runs as before, and a call with an animatable of the wrong type still fails as it did. The location is equal, with the same strings, so every texture, render type and cache lookup answers the same; there is just one location object per model and getter instead of a new one per call.

**Idea:** Collections Of Optimizations, idea text only (it does this by hand for Born in Chaos and Iron's Spellbooks models)

**Measured:** offline (Core Ultra 9 285K) on all 878 loadable GeckoLib model classes of the pack, every getter with three kinds of argument answered exactly as before (15,420 checks). Per call 24-33 ns and 24 bytes before, 15-16 ns and none with the switch (without AllTheLeaks' interning hook, which the game also runs for every new location).

---

### molang_number_precheck

**Since:** 1.0.45 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeckoMolangPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/number_prechecks/GeckoMolangPrecheckMixin.java)

**GeckoLib Molang numbers without exceptions.** GeckoLib reads every text keyframe value by trying the number parser first and catching its exception when the value is a formula (12,812 exceptions with full stack traces per parse pass in this pack). A value that cannot be a number now goes into GeckoLib's own catch block without a stack trace; it parses the formula exactly as before.

**Idea:** Collections Of Optimizations (geckolib.parseMolangNumbersWithoutExceptions), idea text only; grammar test ours

With Collections Of Optimizations (tested 5.1, client): its option geckolib.parseMolangNumbersWithoutExceptions changes the same number parse. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 9,901 -> 7,665 ns per text keyframe value (80 extra frames: 10,895 -> 7,307 ns); 149,143 values identical (Core Ultra 9 285K, JDK 25)

---

### geckolib_texture_template_memo

**Since:** 1.0.49 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeoModelTextureTemplateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_constant_resources/GeoModelTextureTemplateMixin.java)

**GeckoLib MCreator textures build each location once per texture name.** MCreator's GeckoLib models build the texture location of every mob every frame from the mob's texture name ("textures/entities/" + name + ".png"), so each frame joins the strings and builds, checks and interns a new location for a name it has seen before. For a model class whose texture getter is proven from its bytecode to be exactly that template, and a mob whose texture name is the plain synced value, the switch keeps the location built for each name (at most 64 names per model class; a class with more names stops looking) and hands it out again; a new name, an invalid name and every other getter run as before. Exact variant: the texture location of a name seen before is the kept location object, equal and with the same strings, instead of a new one per frame.

**Idea:** Collections Of Optimizations (borninchaos.reuseModelLocations), idea text only

**Measured:** 382 MCreator texture templates in 22 GeckoLib jars of the pack, 190,715 shadow comparisons without a difference; 213.5 ns and 144 B -> 80.0 ns and 24 B per call on JDK 21 (JDK 25: 226.7 -> 112.3 ns), median of 15 interleaved rounds on Ryzen 9 3900X

---

### geckolib_bone_lookup_memo

**Since:** 1.0.49 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`BakedGeoModelBoneMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_lean/BakedGeoModelBoneMemoMixin.java), [`GeoBoneCountingChildrenMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_lean/GeoBoneCountingChildrenMixin.java), [`BuiltinTopLevelListMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_lean/BuiltinTopLevelListMixin.java)

**GeckoLib bone lookups by name from an index.** A baked GeckoLib model found a bone by name by searching its whole bone tree on every call; GeckoLib's own renderers never ask, but several mods' renderers do every frame. With this switch each baked model indexes its bones by name once and answers from the index while the bone tree is unchanged: any change to any bone list (add, remove, set, sort, clear, through list methods, iterators or sublists) rebuilds the index at the next lookup, and a model the index cannot vouch for (another model factory, bone types that override their name or child list, cycles, a list that handed out its raw array) keeps GeckoLib's search. The same bone is found as before. Exact variant: GeckoLib's bone child lists and its built-in factory's top-level bone list are a counting subclass of the same list type (their class differs; elements and order are the same).

**Idea:** Collections Of Optimizations (geckolib.cacheBoneLookup), idea text only

With Collections Of Optimizations: COO's geckolib.cacheBoneLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 460,338 lookups after 76,723 random changes through 39 list operations, 0 differences; a lookup 84 -> 15 ns (8 bones), 268 -> 13 ns (30 bones), 532 -> 13 ns (60 bones), 185-1,210 -> 13 B (Ryzen 9 3900X)

---

### geckolib_distant_pose_hold

**Since:** 1.0.49 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`GeoModelPoseHoldMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_lean/GeoModelPoseHoldMixin.java), [`AnimationProcessorEpochMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_lean/AnimationProcessorEpochMixin.java), [`AnimationControllerTickOffsetAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/geckolib_lean/AnimationControllerTickOffsetAccessor.java)

**Small distant GeckoLib mobs re-pose once per tick.** GeckoLib runs every animation controller and poses the model again for every animated mob on every frame, and once more in a shader pack's shadow pass. With this switch a mob that is less than the set number of pixels tall on screen (from its size, its distance, the field of view with zoom, and the window height) and is not a player, the camera entity, a boss, riding or ridden, gets back its own pose from earlier in the same tick instead. It animates every frame while an animation change, a triggered animation, a sound, particle or script keyframe or the end of an animation stage is due, and head turning and other per-frame tweaks still run every frame. It stands aside when GeckoLib Animation Optimizer is installed.

**Trade-off** (off by default): small distant mobs move their animated parts 20 times a second instead of every frame (at most one tick behind), and an animation change they start shows up to one tick later.

**Value:** on-screen height in pixels below which a mob counts as small, default 24 (COO ships 0 as its off position and names 24 as its example), range 1-256

**Idea:** Collections Of Optimizations (geckolib.holdDistantPosePixels), idea text only

With Collections Of Optimizations: COO's geckolib.holdDistantPosePixels makes the same change. That option is a number of pixels whose default, 0, is off, so Bons and Furious counts any value as off: while this switch is on it applies and leaves COO's copy out; while it is off, COO's copy runs as COO is set. One log line says which.

**Measured:** posing 30 animated bones 5,437 ns and 17,272 B per frame, restoring a saved pose 106 ns and 0 B; twin runs (every frame vs the switch): 3,819 of 4,800 frames held, every frame that animated equal bit for bit, sound keyframe events equal (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.

---

### geckolib_armor_texture_path

**Since:** 1.1.3 · **Target:** GeckoLib 4.8.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeoArmorLayerNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_armor_texture_path/GeoArmorLayerNameMixin.java)

**GeckoLib: armour on GeckoLib mobs no longer builds its texture name every frame.** The same as forge_armor_texture_path for armour that GeckoLib draws on its own mobs: the finished texture name is kept per material, layer and overlay, and the item is still asked for its own texture every time.

**Idea:** Collections Of Optimizations (forge.armorTexturePathCache), idea text only; the code is ours

**Measured:** outside the game, one question for a texture: 378 -> 51 ns and 782 -> 80 bytes (Ryzen 9 3900X), 193 -> 28 ns (Core Ultra 9 285K). No mod in our test pack draws armour through this GeckoLib layer, so it was not seen at work in the game.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `forge.armorTexturePathCache` is on, with one log line, because both make the same change. The rule comes from its patch list and option texts; the two mods were not run together.

---

### geckolib_quad_direct

**Since:** 1.1.3 · **Target:** GeckoLib 4.8.4 with Oculus 1.8.0 and Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeoQuadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_entity_quad/GeoQuadMixin.java)

**GeckoLib: a whole model quad written at once with shaders on.** GeckoLib draws the models of many modded mobs quad by quad, corner by corner. With a shader pack the switch hands a whole quad to the vertex buffer in one step, with the same arithmetic, and the bytes are the same as before. It needs oculus_entity_quad_direct and geckolib_quad_vectors and falls back to the normal way whenever the first of them would.

**Idea:** ours

**Measured:** outside the game, with oculus_entity_quad_direct on both times: a quad 110 -> 70 ns (Ryzen 9 3900X), 86 -> 52 ns (Core Ultra 9 285K). 176,000 quads compared with the normal way, every byte the same. The gain in frames per second is not measured yet.
