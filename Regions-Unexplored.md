# Regions Unexplored

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 205-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Regions Unexplored 0.5.6+1.20.1** (mod id `regions_unexplored`): an item's fuel burn time is looked up once, then repeated for that item. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`regionsunexplored_fuel_burn_memo`](#regionsunexplored_fuel_burn_memo) | Regions Unexplored 0.5.6+1.20.1 | BOTH | 1.0.30 | opt |

---

### regionsunexplored_fuel_burn_memo

**Since:** 1.0.30 · **Target:** Regions Unexplored 0.5.6+1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`FurnaceBurnTimesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/regionsunexplored_c2/FurnaceBurnTimesMixin.java), [`ItemFuelMemoSlotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/regionsunexplored_c2/ItemFuelMemoSlotMixin.java)

**Regions Unexplored: an item's fuel burn time is looked up once, then repeated for that item.** Forge asks every fuel listener for every non-empty stack whose burn time anyone wants: JEI's fuel list goes through the whole ingredient list on every world join, and furnaces, hoppers and other mods ask again. Regions Unexplored's listener compared the item with 422 of its own items each time (a registry lookup per comparison, all 422 for any item that is not one of them). The first time an item is asked about, the listener now runs unchanged while its burn-time calls are recorded (none for most items, two for the painted slabs: 300, then 150); later events for that item make the same calls in the same order. The listener reads nothing but the item, and its own items are fixed once the game has registered them, so every event ends with the same burn time and the same cancellation; a run that throws is not remembered. The answer is kept on the item itself (one field per item), so items are told apart exactly as the listener's own comparisons do.

**Measured:** on Regions Unexplored's own class, 5.0 us and 12.9 KB of garbage per event (2.1 us / 6.5 KB with plain vanilla item lookups) became 7-10 ns and 0 bytes (median of 9 alternating rounds, 42,780 events each); 386,324 checks against the untransformed class (2,139 items x 10 entry states, exceptions, 8 threads) and 358,499 shadow comparisons matched. In game the listener was about 0.5 s of the client thread at every JEI start. With Collections Of Optimizations (tested 4.6): its option regionsunexplored.cacheFurnaceBurnTimes remembers the same burn times. While that option is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which (since 1.0.36).
