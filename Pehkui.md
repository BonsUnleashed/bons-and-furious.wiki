# Pehkui

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Pehkui 3.8.2** (mod id `pehkui`): scale ticks no longer build callbacks for callback lists that are empty. Since 1.0.49 every scale type of an entity, not only the nine in Pehkui's small array, is answered from a per-entity array without taking the lock of Pehkui's map. A trade-off that ships switched off lets Pehkui's own typed scale modifiers keep their scale type, which makes them faster but every other mod's typed modifier a little slower. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`pehkui_scale_cache_all_types`](#pehkui_scale_cache_all_types) | Pehkui 3.8.2 | BOTH | 1.0.49 | opt |
| [`pehkui_scale_tick_callbacks`](#pehkui_scale_tick_callbacks) | Pehkui 3.8.2 | BOTH | 1.0.28 | opt |
| [`pehkui_typed_modifier_memo`](#pehkui_typed_modifier_memo) | Pehkui 3.8.2 | BOTH | 1.0.49 | change |

---

### pehkui_scale_tick_callbacks

**Since:** 1.0.28 · **Target:** Pehkui 3.8.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ScaleUtilsTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pehkui/ScaleUtilsTickMixin.java)

**Pehkui scale ticks without empty callback loops.** Pehkui ticks all 32 scale types of every entity every tick, and each tick handed a new lambda to the pre-tick and the post-tick callback list, although both lists are empty unless an addon registers a callback: about 64 objects per entity per tick. The lambda is now built, and the list walked, only when the list has callbacks; a non-empty list runs exactly as before, in the same order.

**Measured:** 32 -> 0 B per scale-type tick; 15-24 -> 9 ns once the call site is shared with other code, as in a full pack (no change in an isolated bench); 717,378 trace lines identical.

---

### pehkui_scale_cache_all_types

**Since:** 1.0.49 · **Target:** Pehkui 3.8.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ScaleTypeIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pehkui_c49/ScaleTypeIndexMixin.java), [`EntityScaleIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pehkui_c49/EntityScaleIndexMixin.java)

**Pehkui answers every scale type of an entity from one array.** Pehkui keeps nine of its 32 scale types in a small per-entity array and looks every other type (and every type another mod adds) up in a locked per-entity map, on every tick (it ticks every type of every entity) and on most scale reads. Each entity now also keeps an array of the scale data that map already returned, indexed by type, so those lookups no longer take the lock; Pehkui creates and stores its scale data exactly as before and every lookup returns the same object.

**Idea:** Collections Of Optimizations (pehkui.cacheEveryScaleType), idea text only

With Collections Of Optimizations: COO's pehkui.cacheEveryScaleType makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a lookup of one of the 23 types Pehkui's small array leaves to its map 11.24 -> 2.55 ns; Pehkui's entity tick 378.3 -> 211.3 ns per entity and tick (falling blocks 373.1 -> 207.9 ns); a client block-reach read 25.96 -> 20.93 ns; Pehkui's nine array types and the server and client eye-height reads unchanged (speed ratios 1.016, 0.999, 1.003); Ryzen 9 3900X, median of 11 alternating JVM rounds

---

### pehkui_typed_modifier_memo

**Since:** 1.0.49 · **Target:** Pehkui 3.8.2 · **Side:** BOTH · **Kind:** change

**Mixin:** [`TypedModifierMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pehkui_c49/TypedModifierMemoMixin.java)

**Pehkui's typed scale modifiers keep their scale type.** Pehkui's built-in scale modifiers (the base, motion, width, height and reach multipliers and divisors) ask a supplier for their scale type every time a scale is worked out. With the switch on, the type Pehkui's own suppliers return (a constant) is kept on the modifier and reused; other mods' modifiers still ask theirs every time, and every answer is the same as before.

**Trade-off** (off by default): Pehkui's own typed modifiers answer their type in 1.03 ns instead of 3.94 ns (a client eye-height read 20.35 -> 17.87 ns), but every other mod's typed modifier pays one more check per call: 4.14 -> 4.80 ns.

**Idea:** Collections Of Optimizations (pehkui.memoModifierType), idea text only

With Collections Of Optimizations: COO's pehkui.memoModifierType makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** getType 3.94 -> 1.03 ns for Pehkui's modifiers and 4.14 -> 4.80 ns for another mod's; a client eye-height read 20.35 -> 17.87 ns and a client block-reach read 25.89 -> 19.84 ns (with the switch above); Ryzen 9 3900X, median of 11 alternating JVM rounds

**Ships switched off.** Set the key to `true` to use it.
