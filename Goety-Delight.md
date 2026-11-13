# Goety Delight

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Goety Delight 1.5.2 (and 1.5.0fix4, 1.5.1)** (mod id `goetydelight`): the log list of its boat plate recipe, which it builds by walking every registered item each time the recipe is checked or shown, is kept until the logs tag is bound again or item ids are remapped. One is a trade-off that ships switched off: when that list is built, each item's tags are asked directly instead of through a throwaway item stack, which cuts a scan of ordinary items to about 40 % of its time but costs a little more for items that make their own default stack. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`goetydelight_log_items_memo`](#goetydelight_log_items_memo) | Goety's Delight 1.5.2 (and 1.5.0fix4, 1.5.1) | BOTH | 1.0.49 | opt |
| [`goetydelight_log_scan_lean`](#goetydelight_log_scan_lean) | Goety's Delight 1.5.2 (and 1.5.0fix4, 1.5.1) | BOTH | 1.0.49 | change |

---

### goetydelight_log_items_memo

**Since:** 1.0.49 · **Target:** Goety's Delight 1.5.2 (and 1.5.0fix4, 1.5.1) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`GdNamedContentsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetydelight_coo49/GdNamedContentsAccessor.java), [`GdRecraftLogsMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetydelight_coo49/GdRecraftLogsMemoMixin.java), [`GdDisplayLogsMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetydelight_coo49/GdDisplayLogsMemoMixin.java)

**Goety's Delight: the boat plate recipe keeps its log list until tags or item ids change.** Goety's Delight builds the list of every log item for its boat plate recipe by walking every registered item and making a throwaway item stack for each, every time the recipe is checked or its result is asked for (crafting, the recipe book, recipe viewers) and, on the client, every 100 ticks while a crafting table shows a boat plate. The list now stays in memory and is handed out again until the logs tag is bound again (a data pack reload, joining a server) or item ids are remapped; the callers only read it.

**Idea:** Collections Of Optimizations (goetydelight.cacheLogItems), idea text only

With Collections Of Optimizations: COO's goetydelight.cacheLogItems makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): 300 trials per side with id remaps, tag rebinds with and without their event and no change between calls: every list equal to a fresh scan in items and order (3,995 checks on the client, 2,028 on the server, 0 failures); shadow mode 334 comparisons, 0 mismatches; with 40,000 registered items against the shipped class (Core Ultra 9 285K; 9 rounds, interleaved, median): one call 1.00 ms and 3.5 MB -> 12.8 ns and 16 B; a call right after the logs tag was bound again (the list is built again, the log test as shipped) 1.191 -> 1.192 ms (the shipped class timed again: 1.182 ms).

---

### goetydelight_log_scan_lean

**Since:** 1.0.49 · **Target:** Goety's Delight 1.5.2 (and 1.5.0fix4, 1.5.1) · **Side:** BOTH · **Kind:** change

**Mixins:** [`GdRecraftLogScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetydelight_coo49/GdRecraftLogScanMixin.java), [`GdDisplayLogScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetydelight_coo49/GdDisplayLogScanMixin.java)

**Goety's Delight: its log scan tests each item's tags without a throwaway stack.** When Goety's Delight does scan for logs, it builds a new item stack for every registered item only to ask whether it is a log. The switch asks the item's own tags directly, which gives the same answer for every item that keeps the game's own default stack (most items); items whose class changes the default stack, the registry holder or damage handling are tested the original way.

**Trade-off** (off by default): the check runs for every item of a scan, so an item that is tested the original way costs a little more than without the switch: a scan of 40,000 such items about 3 % more on a Core Ultra 9 285K, while a scan of ordinary items takes about 40 % of its time. With goetydelight_log_items_memo on, scans only run after a tag reload or an id remap. None of Goety's Delight's code is copied.

**Idea:** Collections Of Optimizations (goetydelight.leanLogScan), idea text only

With Collections Of Optimizations: COO's goetydelight.leanLogScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): every vanilla item and generated items that override those methods, on both sides: the same answers as the original test (1,252 of 1,263 answered directly, the rest by the original test); against the shipped class (9 rounds, interleaved, median): 40,000 registered items one scan 1.07 ms and 3.5 MB -> 0.41 ms and 7 KB; 40,000 items that all make their own default stack 551.8 -> 566.7 us.

**Ships switched off.** Set the key to `true` to use it.

**Fixed in 1.0.50.** In 1.0.49.2 this switch did almost nothing: it counted nearly every item class as one that changes three of the checked methods, which those classes only inherit from Forge, and ran the original test for them. The answers were right; the saving is back.
