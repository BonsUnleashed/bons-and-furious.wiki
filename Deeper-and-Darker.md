# Deeper and Darker

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Deeper and Darker 1.3.3** (mod id `deeperdarker`): the check it runs on every block a player breaks returns at once unless the block is crystallized amber, an ice lily or an ancient vase, instead of first reading the Silk Touch level of the tool in hand. Two are gameplay fixes that ship switched off: a sculk jaw bites once each time it closes instead of on every tick while it stays shut, and it spares creative players, sneaking players and Deeper and Darker's own sculk monsters inside it, as it already does when they step on it. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`deeperdarker_break_block_first`](#deeperdarker_break_block_first) | Deeper and Darker 1.3.3 | SERVER | 1.0.49 | opt |
| [`deeperdarker_sculk_jaw_inside_guards`](#deeperdarker_sculk_jaw_inside_guards) | Deeper and Darker 1.3.3 | BOTH | 1.0.49 | change |
| [`deeperdarker_sculk_jaw_single_bite`](#deeperdarker_sculk_jaw_single_bite) | Deeper and Darker 1.3.3 | BOTH | 1.0.49 | change |

---

### deeperdarker_break_block_first

**Since:** 1.0.49 · **Target:** Deeper and Darker 1.3.3 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`DeeperDarkerBreakEventMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/deeperdarker_coo49/DeeperDarkerBreakEventMixin.java)

**Deeper and Darker: its block-break check looks at the block first.** Deeper and Darker checks every block any player breaks (vein-miner and drill breaks included), and the first thing it does is read the Silk Touch level of the tool in hand, which walks the tool's whole enchantment list; only then does it check whether the block is one of the three it handles (crystallized amber, the ice lily and the ancient vase). The switch returns at once for every other block; for those three Deeper and Darker's own code runs as before. Reading the Silk Touch level changes nothing, so no break changes. None of Deeper and Darker's code is copied.

**Idea:** Collections Of Optimizations (deeperdarker.leanBreakEvent), idea text only

With Collections Of Optimizations: COO's deeperdarker.leanBreakEvent makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 3,021 breaks (every block, with an empty hand, a Silk Touch pickaxe and an enchanted sword) leave the event as before; for stone broken with a 3-enchantment sword the Silk Touch read alone costs 290 ns and 400 bytes, the whole handler with the switch 3.5 ns and none (Ryzen 9 3900X, interleaved medians).

---

### deeperdarker_sculk_jaw_inside_guards

**Since:** 1.0.49 · **Target:** Deeper and Darker 1.3.3 · **Side:** BOTH · **Kind:** change

**Mixin:** [`SculkJawGuardsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/deeperdarker_coo49/SculkJawGuardsMixin.java)

**Deeper and Darker: an open sculk jaw spares whom its bite spares.**

**Gameplay fix** (off by default): a sculk jaw does not bite creative players, sneaking players or Deeper and Darker's own sculk monsters that step on it, but anything that ends up inside the jaw is bitten anyway. With this on the jaw spares the same three inside it too. None of Deeper and Darker's code is copied.

**Idea:** Collections Of Optimizations (deeperdarker.fixSculkJawGuards), idea text only

With Collections Of Optimizations: COO's deeperdarker.fixSculkJawGuards makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: creative, crouching and plain players, a sculk monster and a plain mob, with the jaw biting and not: switch off = the bite is tried for every living entity, as before; on = skipped for exactly those three.

**Ships switched off.** Set the key to `true` to use it.

---

### deeperdarker_sculk_jaw_single_bite

**Since:** 1.0.49 · **Target:** Deeper and Darker 1.3.3 · **Side:** BOTH · **Kind:** change

**Mixin:** [`SculkJawSingleBiteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/deeperdarker_coo49/SculkJawSingleBiteMixin.java)

**Deeper and Darker: a sculk jaw bites once per close.**

**Gameplay fix** (off by default): when a sculk jaw snaps shut on something it bites once, and then keeps biting whatever is inside it on every tick for as long as it stays shut (35 ticks; with the usual damage cooldown about 3 damage every half second, around 12 in all). With this on the jaw bites once and stays quiet until it opens again. None of Deeper and Darker's code is copied.

**Idea:** Collections Of Optimizations (deeperdarker.fixSculkJawRepeatBite), idea text only

With Collections Of Optimizations: COO's deeperdarker.fixSculkJawRepeatBite makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: the same five kinds of entity: with this on nothing inside a shut jaw is bitten again; a jaw that is not shut, and everything with the switch off, behave as before.

**Ships switched off.** Set the key to `true` to use it.
