# Opposing Force

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Opposing Force 2.0.3** (mod id `opposing_force`): when mobs check whether they can see an entity, the stealth bonuses of its six equipment slots are read once per entity per tick and reused for the later checks in that tick while each slot holds the same item, instead of being read again for every mob; an item swapped in is seen at once. It is a trade-off that ships switched off: an item changed in place during a tick, or another mod's bonus that changes during the tick, is seen from the next tick on (at most 50 ms later). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`opposing_force_stealth_tick_memo`](#opposing_force_stealth_tick_memo) | Opposing Force 2.0.3 | BOTH | 1.0.49 | change |

---

### opposing_force_stealth_tick_memo

**Since:** 1.0.49 · **Target:** Opposing Force 2.0.3 · **Side:** BOTH · **Kind:** change

**Mixins:** [`LivingEntityStealthMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/opposing_force_coo49/LivingEntityStealthMemoMixin.java), [`StealthVisibilityMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/opposing_force_coo49/StealthVisibilityMemoMixin.java)

**Opposing Force: stealth gear read once per tick.** Opposing Force lowers how visible an entity is by the stealth on its gear. It reads all six equipment slots every time a mob checks whether it can see that entity, and every read asks the item for its bonuses and lets every mod adjust them: twenty mobs scanning one player in a tick read the same six items twenty times. With the switch on the bonuses of a slot are read once per entity per tick and reused for later checks in that tick while the slot holds the same item; an item swapped in is seen at once.

**Trade-off** (off by default): an item changed in place during a tick (its data, damage or count edited without being swapped), or another mod's bonus that changes during the tick, is seen from the next tick on (at most 50 ms later).

**Idea:** Collections Of Optimizations (opposingforce.cacheStealthVisibility), idea text only

With Collections Of Optimizations: COO's opposingforce.cacheStealthVisibility makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Opposing Force 2.0.3 (Ryzen 9 3900X): 1,000 random worlds: 61,599 visibility checks with gear changed only between ticks gave the same answers; with changes inside ticks the only differences (8,357 of 42,170) came after such a change, and the next tick agreed again; with 10 checks per tick 1,678.7 -> 565.2 ns per check (5,688 -> 1,908 bytes), with one check per tick 1,539.6 -> 1,606.1 ns

**Ships switched off.** Set the key to `true` to use it.
