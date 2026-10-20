# Ars Nouveau

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Ars Nouveau 4.12.7** (mod id `ars_nouveau`): mana discounts are added up in a plain local number, and perk snapshots are written straight into the final list. Since 1.0.44 a full rewind history is compacted with one array move. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`ars_direct_perk_snapshots`](#ars_direct_perk_snapshots) | Ars Nouveau 4.12.7 | BOTH | 1.0.12 | opt | **−33.6 %** |
| [`ars_primitive_mana_discounts`](#ars_primitive_mana_discounts) | Ars Nouveau 4.12.7 | BOTH | 1.0.12 | opt | −18.7 % |
| [`ars_rewind_stack_compaction`](#ars_rewind_stack_compaction) | Ars Nouveau 4.12.7 | BOTH | 1.0.44 | opt | 64.9 → 29.5 ns per push onto a full rewind history |

---

### ars_primitive_mana_discounts

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-mana.js`
**Patched:** `com.hollingsworth.arsnouveau.api.util.ManaUtil.getPlayerDiscounts`
**Mixin (since 1.0.20):** [`ManaUtilMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ars_nouveau/ManaUtilMixin.java)

**What upstream did.** Allocated an `AtomicInteger` to carry a result out of a synchronous Curios `LazyOptional` callback, then kept using atomic additions for the armour slots and the casting item. This runs on every spell cost calculation (`SpellResolver` and both spell-book screens).

**What the patch does.** Resolves the same `LazyOptional` once, traverses the same handlers, and accumulates in an ordinary local `int`.

**What stays the same.** The repeated `getSlots()` checks, equipment callback order, integer overflow behaviour, null-entity behaviour and the final casting-item callback. Nothing is cached and no cost changes; native tests covered capability invalidation, custom discount items, exception order and spell outcomes.

**Measured.** mana-four-armor 107.15 → 87.13 ns (−18.7 %, 336 → 320 B).

---

### ars_direct_perk_snapshots

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-perks.js`
**Patched:** `com.hollingsworth.arsnouveau.api.util.PerkUtil.getPerksFromLiving`
**Mixin (since 1.0.20):** [`PerkUtilMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ars_nouveau/PerkUtilMixin.java)

**What upstream did.** For every armour stack it called `getPerksFromItem`, which built an intermediate `ArrayList`, then copied that list into the final `ArrayList`: a temporary list and an extra array copy per slot, on every spell cast, spell/effect resolution and spell-damage hook.

**What the patch does.** Appends each holder's current perk collection directly into the final fresh list. `getPerksFromItem`'s public behaviour is unchanged for other callers; each holder and collection is obtained at the same point, and the complete snapshot is finished before event callbacks consume it.

**What stays the same.** Fresh snapshots, equipment order, duplicates and nulls, and custom holder collection `toArray()` behaviour; no cross-call cache.

**Measured.** perks-four-armor **592.51 → 393.16 ns (−33.6 %), 1,768 → 1,224 B**.

---

### ars_rewind_stack_compaction

**Since:** 1.0.44 · **Target:** Ars Nouveau 4.12.7 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`FixedStackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ars_rewind/FixedStackMixin.java)

**Ars Nouveau rewind history compaction.** One array move for full histories; retains capacity, ordering, iterators and subclass callbacks.

**Measured** (1.0.44, the real Ars Nouveau 4.12.7 class in four separate launches of the reference pack, Core Ultra 9 285K): 64.9 → 29.5 ns per push onto a full rewind history, 54 % less, with the same stack contents in every check.
