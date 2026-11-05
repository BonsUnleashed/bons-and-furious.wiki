# Cucumber

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Cucumber 7.0.16** (mod id `cucumber`): a block entity's update packet is built only when a player is in range to receive it. Since 1.0.49 a fix reads and reports a broken Cucumber tags file once, instead of again with a full stack trace for every Cucumber tag recipe at every join and reload, until the file changes; on the client the "Hold CTRL for tags" tooltip line is added without building and sorting three tag lists every frame. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cucumber_tag_file_failure_memo`](#cucumber_tag_file_failure_memo) | Cucumber 7.0.16 | BOTH | 1.0.49 | fix |
| [`cucumber_tag_tooltip_presence_first`](#cucumber_tag_tooltip_presence_first) | Cucumber 7.0.16 | CLIENT | 1.0.49 | opt |
| [`cucumber_tile_dispatch_range_first`](#cucumber_tile_dispatch_range_first) | Cucumber 7.0.16 | BOTH | 1.0.28 | opt |

---

### cucumber_tile_dispatch_range_first

**Since:** 1.0.28 · **Target:** Cucumber 7.0.16 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TileEntityHelperDispatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cucumber/TileEntityHelperDispatchMixin.java)

**Cucumber block entity updates built only for someone.** Cucumber sends a block entity's update by first building the packet (its whole saved data: inventory, energy, progress) and then sending it to each player within 64 blocks. Mystical Agriculture's machines do this every tick they run, so an unattended machine wrote its data every tick for nobody. The switch asks Cucumber's own range question first and builds the packet only when someone is in range; the players, their order and the packet are unchanged. Block entities whose class builds its own update packet keep the original order.

**Measured:** 782 ns and 3,664 B -> 3 ns and 0 B per dispatch with nobody in range, on real classes; 117,093 checks identical.

---

### cucumber_tag_file_failure_memo

**Since:** 1.0.49 · **Target:** Cucumber 7.0.16 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`CucumberTagFileMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cucumber_coo49/CucumberTagFileMemoMixin.java)

**Cucumber: a broken cucumber-tags.json is reported once, not once per recipe.** Cucumber looks up an output item for every tag it has not mapped yet by opening config/cucumber-tags.json and reading the whole file. When that file is broken, every such lookup (one per Cucumber tag recipe, again at every join and reload) opens and reads it again and writes the same error with a full stack trace to the log, then answers nothing (air). With the switch, once the file failed to read, further lookups answer air at once while the file stays exactly as it was (same size and time stamp); any edit, a deleted file or Cucumber's own tag reload reads it again. Mapped tags, valid files and the answers themselves are unchanged.

**Idea:** Collections Of Optimizations (cucumber.cacheTagLookup), idea text only

With Collections Of Optimizations: COO's cucumber.cacheTagLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X): 500 lookups with a broken file wrote 500 error lines without the switch and 1 with it, with the same answer (air) for every lookup; an edited broken file and a tag reload each give one more line; a valid file, a fixed file and a deleted file gave the same answers either way; 1,175 checks.

---

### cucumber_tag_tooltip_presence_first

**Since:** 1.0.49 · **Target:** Cucumber 7.0.16 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CucumberTagTooltipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cucumber_coo49/CucumberTagTooltipMixin.java)

**Cucumber: the "Hold CTRL for tags" tooltip line without building the tag lists.** With Cucumber's tag tooltips and advanced tooltips (F3+H) on, every hovered item builds three lists every frame (its block's tags, its item tags and its fluids' tags, sorted) just to print "Hold CTRL for tags" when one of them is not empty. Without CTRL held the switch only checks whether any of them has a tag, and adds the same line; Cucumber's fluid lookup is still made once, as before. With CTRL held, or with the tooltips off, nothing changes.

**Idea:** Collections Of Optimizations (cucumber.leanTagTooltip), idea text only

With Collections Of Optimizations: COO's cucumber.leanTagTooltip makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X): 3,762 tooltips over all 1,254 vanilla items with random block, item and fluid tags, tooltips and advanced tooltips on and off: the same lines and the same fluid lookups with the switch on and off; a tooltip of a tagged block item 532.3 -> 153.8 ns and 1,408 -> 384 bytes.
