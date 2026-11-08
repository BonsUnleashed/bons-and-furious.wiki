# Celestial Enchantments

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Celestial Enchantments 1.3.7** (mod id `celestial_enchantments`): every fourth tick it builds seven lists of the enchantments on each living creature's six equipment slots to find the ones that act each tick, even when nothing the creature wears is enchanted. The work is now skipped when no slot holds an item with data, cut short when the first list holds none of its enchantments, and the lists of slots whose item has no data are left out; the same enchantments act. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`celestialenchantments_tick_enchant_precheck`](#celestialenchantments_tick_enchant_precheck) | Celestial Enchantments 1.3.7 | BOTH | 1.0.49 | opt |

---

### celestialenchantments_tick_enchant_precheck

**Since:** 1.0.49 · **Target:** Celestial Enchantments 1.3.7 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CeTickPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/celestialenchantments_coo49/CeTickPrecheckMixin.java)

**Celestial Enchantments skips its enchantment scan for equipment with nothing for it.** Every fourth tick, for every living creature on both sides, Celestial Enchantments builds seven lists of the enchantments on the creature's six equipment slots to find the ones that act each tick, even when nothing it wears is enchanted (almost every mob). The switch skips the work when no equipment slot holds an item with data, skips the per-slot lists when the first list found none of its enchantments, and leaves out the lists of slots whose item has no data. The enchantments that act are the same.

**Idea:** Collections Of Optimizations (celestialenchantments.skipUnenchantedTick, celestialenchantments.leanSlotEnchScan), idea text only

With Collections Of Optimizations: COO's celestialenchantments.leanSlotEnchScan, celestialenchantments.skipUnenchantedTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler, 30,000 random ticks: the same enchantment calls in the same order; against the unmodified handler class (as Celestial Enchantments ships it, in its own class loader) per fourth tick: nothing equipped 52.5 -> 13.8 ns, plain gear 134.2 -> 64.8 ns, a damaged sword with an enchanted chest 658.8 -> 320.9 ns, every slot enchanted 6,335.8 -> 6,209.8 ns, other ticks 3.8 ns either way (Ryzen 9 3900X).
