# Lootr

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Lootr 0.7.35.94** (mod id `lootr`), server-side: every chest still waiting to become a Lootr chest remembers which chunk test held it back, and on the next tick repeats only that test (after Lootr's own checks of the level, age and own chunk) instead of up to 26 chunk-loaded tests and 25 lookups. Once it passes, Lootr's full checks run again, so every chest is converted in the same tick and order as before; none is delayed or capped. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`lootr_ticker_blocker_memo`](#lootr_ticker_blocker_memo) | Lootr 0.7.35.94 | SERVER | 1.0.49 | opt |

---

### lootr_ticker_blocker_memo

**Since:** 1.0.49 · **Target:** Lootr 0.7.35.94 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`TileTickerEntryMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lootr_c49/TileTickerEntryMemoMixin.java), [`TileTickerMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lootr_c49/TileTickerMemoMixin.java)

**Lootr's waiting chests repeat only the chunk test that held them back.** Every tick Lootr re-checks every chest still waiting to become a Lootr chest: up to 26 chunk-loaded tests and 25 "ever loaded" lookups per chest until one fails, and while players explore hundreds of chests wait. Each waiting chest now remembers which test failed; the next tick repeats only that test (after Lootr's own checks of the level, age and own chunk), and runs Lootr's full checks again as soon as it passes. Lootr converts a chest only when every test passes, so every chest is converted in the same tick and order as before; no conversion is delayed and none is capped.

**Idea:** Collections Of Optimizations (lootr.tileTickerInterval, lootr.tileTickerBudget), idea text only; remembering the failing test instead of an interval or a budget is ours

With Collections Of Optimizations: COO's lootr.tileTickerInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** per waiting chest and tick 692 -> 88 ns (a chunk of its area not loaded) and 658 -> 111 ns (a chunk never loaded before); a new chest that converts on its first check unchanged (1,459 -> 1,479 ns, ratio 1.00); Ryzen 9 3900X, median of 9 alternating JVM rounds
