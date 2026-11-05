# Tooltip Overhaul

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Tooltip Overhaul 2.0.6** (mod id `tooltipoverhaul`), client-side: while a tooltip is shown, each frame definition keeps the tag keys it parsed instead of parsing its tag names again every time it is checked, which is every frame. The tooltip gets the same frame. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`tooltipoverhaul_frame_tag_keys_memo`](#tooltipoverhaul_frame_tag_keys_memo) | Tooltip Overhaul 2.0.6 | CLIENT | 1.0.49 | opt |

---

### tooltipoverhaul_frame_tag_keys_memo

**Since:** 1.0.49 · **Target:** Tooltip Overhaul 2.0.6 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`FrameTagKeysMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tooltipoverhaul_c49/FrameTagKeysMixin.java)

**Tooltip Overhaul: frame definitions keep their parsed tag keys.** While a tooltip is shown, Tooltip Overhaul checks every loaded frame definition on every frame, and for each one whose item list does not name the item it parses the definition's tag names again (a new resource location and a tag key lookup per name). With this switch each definition keeps the tag keys it parsed and uses them again while its tag names are unchanged (the same names in the same places); any change parses them again, and a name that cannot be parsed fails exactly as before. The chosen frame is the same.

**Idea:** Collections Of Optimizations (tooltipoverhaul.cacheFrameTagKeys), idea text only

With Collections Of Optimizations: COO's tooltipoverhaul.cacheFrameTagKeys makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** frame matching over 30 frame definitions with 1-3 tags that do not name the item: 11,925 -> 1,320 ns and 21,056 -> 960 bytes per tooltip frame; 3,000 random setups (invalid and changing tag names included): 103,351 frame scores and 11,397 errors the same as without the switch (Ryzen 9 3900X)
