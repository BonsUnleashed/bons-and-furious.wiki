# Magic, guns and space

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 82-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls in **Ars Nouveau 4.12.7**, **Timeless and Classics Zero (TaCZ) 1.1.5**, **Ice and Fire 2.1.13-1.20.1-beta-5** and **Ad Astra 1.15.20**. Ice and Fire's two generation fixes are on [[Structures and world generation]]; the entry here is its capability bookkeeping.

| Key | Target | Side | Since | Result |
|---|---|---|---|---|
| [`ars_primitive_mana_discounts`](#ars_primitive_mana_discounts) | Ars Nouveau `ManaUtil.getPlayerDiscounts` | BOTH | 1.0.12 | −18.7 % |
| [`ars_direct_perk_snapshots`](#ars_direct_perk_snapshots) | Ars Nouveau `PerkUtil.getPerksFromLiving` | BOTH | 1.0.12 | **−33.6 %** |
| [`tacz_sync_scope`](#tacz_sync_scope) | TaCZ synced-data holder | BOTH | 1.0.0 | 128 → 16 B per tick |
| [`tacz_sync_collections`](#tacz_sync_collections) | TaCZ `DataHolder`, `SyncedEntityDataEvent` | BOTH | 1.0.1 | 77–81 % less allocation |
| [`iceandfire_lazy_reference_lists`](#iceandfire_lazy_reference_lists) | Ice and Fire `ChainData`, `MiscData` | BOTH | 1.0.12 | 84 → 56 B mixed initialise |
| [`adastra_gravity_primitive`](#adastra_gravity_primitive) | Ad Astra `GravityApiImpl.getGravity` | BOTH | 1.0.4 | cold path only |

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

### tacz_sync_scope

**Since:** 1.0.0 · **Scripts (1.0.19 and earlier):** `bons_and_furious-SyncedEntityData.js`, `bons_and_furious-LivingEntityMixin.js` · **Helper:** [`agentcraft.pure.TaCZScope`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/pure/TaCZScope.java)
**Patched:** `com.tacz.guns.entity.sync.core.SyncedEntityData.getDataHolder` and TaCZ's `LivingEntityMixin.onTickServerSide`
**Mixins (since 1.0.20):** [`SyncedEntityDataMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tacz/SyncedEntityDataMixin.java), [`TaczLivingEntityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tacz/TaczLivingEntityMixin.java)

**What upstream did.** TaCZ's server-side living-entity tick resolved the entity's synced-data capability holder **separately for each of eight adjacent state writes**, every tick, for every living entity.

**What the patch does.** Opens a scope around those writes so the holder is resolved once and reused. The handle is checked for validity; a different entity or an absent holder falls back to the original lookup; scopes nest; exceptions clean the scope up.

**What stays the same.** Every setter, tick, dirty flag, registration check, packet payload and invalidation; no entity is retained after the scope ends. 27,398 native dedicated-server assertions, including 200 randomised update sequences and 4,000 parallel scope iterations.

**Measured.** Eight holder resolutions: **128 → 16 B** and 0.378 → 0.235 µs per tick (medians of eight alternating rounds).

---

### tacz_sync_collections

**Since:** 1.0.1 · **Scripts (1.0.19 and earlier):** `bons_and_furious-DataHolder.js`, `bons_and_furious-SyncedEntityDataEvent.js` · **Helper:** `AcCollections`
**Patched:** `DataHolder.gatherDirty` / `gatherAll` and `SyncedEntityDataEvent.onServerTick`
**Mixins (since 1.0.20):** [`DataHolderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tacz/DataHolderMixin.java), [`SyncedEntityDataEventMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tacz/SyncedEntityDataEventMixin.java)

**What upstream did.** Built the per-tick dirty-data lists and the packet routing lists with stream collectors.

**What the patch does.** Ordered `ArrayList` loops that keep gather, self-send, tracking-send and clean as separate phases in the original order.

**What stays the same.** Entry identity, collection order, mutable-list behaviour, dirty-state transitions, self/tracking membership and byte-for-byte packet serialisation; equal across 2,000 randomised sequences in the native server fixture.

**Measured.** Dirty collection **432 → 80 B** per call and routing 688 → 160 B per call (77–81 % less allocation).

---

### iceandfire_lazy_reference_lists

**Since:** 1.0.12 · **Scripts (1.0.19 and earlier):** `furious10-chains.js` (`ChainData`), `furious10-scepters.js` (`MiscData`)
**Patched:** `com.github.alexthe666.iceandfire.entity.props.ChainData.initialize` / `serialize` and `MiscData.initialize`
**Mixins (since 1.0.20):** [`ChainDataMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/ChainDataMixin.java), [`MiscDataMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/MiscDataMixin.java)

**What upstream did.** The chain and scepter capability data allocated entity lists in `initialize` before knowing whether any saved reference resolves, and `ChainData.serialize` created a UUID `ListTag` even when `chainedTo` was null, a tag that was never inserted anywhere.

**What the patch does.** Starts with no list and allocates on the first accepted entity; moves the UUID tag construction inside the existing non-null branch.

**What stays the same.** Lookup order, duplicates, ID/UUID precedence, missing-reference handling, initialisation flags and the UUID path's client-update flag even when nothing resolves; the empty `chainedData` compound and all NBT keys and types; chains, scepter behaviour, network timing and update flags.

**Measured.** chain-mixed-initialize 28.05 → 24.54 ns (−12.5 %, 84 → 56 B) and chain-mixed-serialize 340.64 → 318.15 ns (−6.6 %, 1,475 → 1,412 B). Two specialised cases are slightly slower and save nothing warm: chain-empty-initialize 7.12 → 8.03 ns and chain-null-serialize 268.69 → 274.63 ns. This is a load, synchronisation and save opportunity, not an every-tick saving.

---

### adastra_gravity_primitive

**Since:** 1.0.4 · **Script (1.0.19 and earlier):** `furious4-GravityApiImpl.js`
**Patched:** `earth.terrarium.adastra.common.systems.GravityApiImpl.getGravity(ResourceKey)`
**Mixin (since 1.0.20):** [`GravityApiImplMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/adastra/GravityApiImplMixin.java)

**What upstream did.** The dimension gravity lookup boxed the planet's gravity through an `Optional`/`Float` chain.

**What the patch does.** Reads the current planet's primitive float directly with the original 9.807 default and division.

**What stays the same.** Lookup frequency and every other gravity overload, event and override.

**Measured.** Warmed timings are neutral to slightly slower within noise (client, planet present 5.75 → 5.83 ns, missing 3.81 → 4.09 ns); cold 105.38 → 47.70 ns (missing planet) and 113.41 → 62.52 ns (present) with 16–32 → 0 B. **This is a cold-path and allocation change with no warmed speedup; switch it off if you prefer stock code.**
