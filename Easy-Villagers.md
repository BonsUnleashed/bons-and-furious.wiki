# Easy Villagers

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Easy Villagers 1.20.1-1.1.39** (mod id `easy_villagers`): its trader, auto trader, farmer, breeder and iron farm blocks with a villager inside mark themselves changed on every tick, even when only the villager's age counter moved, and each mark flags the chunk for saving and updates the comparators around the block. It is a trade-off that ships switched off: with it on, that idle mark runs once every few ticks (20 by default, adjustable), so nearby comparators hear it later and a chunk saved in between can keep a villager's age counter up to one interval behind, while marks after real work, such as a trade, a crop or an inventory change, are untouched. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`easyvillagers_dirty_mark_interval`](#easyvillagers_dirty_mark_interval) | Easy Villagers 1.20.1-1.1.39 | BOTH | 1.0.49 | change |

---

### easyvillagers_dirty_mark_interval

**Since:** 1.0.49 · **Target:** Easy Villagers 1.20.1-1.1.39 · **Side:** BOTH (iron farm both sides, the others server) · **Kind:** change

**Mixins:** [`TraderDirtyMarkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/easyvillagers_coo49/TraderDirtyMarkMixin.java), [`FarmerDirtyMarkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/easyvillagers_coo49/FarmerDirtyMarkMixin.java), [`BreederDirtyMarkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/easyvillagers_coo49/BreederDirtyMarkMixin.java), [`IronFarmDirtyMarkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/easyvillagers_coo49/IronFarmDirtyMarkMixin.java)

**Easy Villagers: trader, farmer, breeder and iron farm blocks mark themselves changed every few ticks instead of every tick.** Every Easy Villagers trader, auto trader, farmer, breeder and iron farm with a villager inside marks itself changed on every tick, even when nothing else happened (the villager's age counter moves by one). Each mark flags the chunk for saving and runs the comparator update: up to eight neighbour block reads and their neighbour notifications. With the switch on that one idle mark runs only every few ticks (the value), each block on its own tick so neighbours take turns. Marks after real work (a trade, a crop, an inventory change, a new workstation) are not touched.

**Trade-off** (off by default): comparators next to these blocks hear the idle updates up to the value minus one ticks later, and a chunk saved between two marks with nothing else changed keeps the villager's age counter (and the iron farm's golem timer) up to that many ticks behind. The save format does not change.

**Value:** ticks between a block's idle marks, default 20 (COO's default), range 1-200 (1 = every tick)

**Idea:** Collections Of Optimizations (easyvillagers.dirtyMarkInterval), idea text only

With Collections Of Optimizations: COO's easyvillagers.dirtyMarkInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Easy Villagers' own block entities, 200 blocks: neighbour block reads per block tick 8 -> 0.4 (in a real world each is a chunk lookup), 34.3 ns and 32 bytes -> 32.6 ns and 2 bytes per block tick with those reads answered instantly; 40,000 ticks at 20 and 8,000 at 2, every mark on the block's mark tick with the same calls, sounds and villager state as without the switch (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
