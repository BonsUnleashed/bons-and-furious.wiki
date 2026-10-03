# Forge

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 82-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls patch **Forge 47.4.16** itself (the loader's own classes, not a mod). Two are pure equivalences on both sides; the render-layer memo is client-only and also covers the hook Oculus adds to the same method. Forge is LGPL-2.1; none of its code is carried, the mixins hold only our own code and call the original methods.

| Key | Patched | Side | Since | Result |
|---|---|---|---|---|
| [`forge_render_layer_memo`](#forge_render_layer_memo) | `ItemBlockRenderTypes.getRenderLayers` (with Oculus 1.8.0's hook) | CLIENT | 1.0.23 | 122 → 50 ns per call |
| [`forge_status_ping_channel_groups`](#forge_status_ping_channel_groups) | `ServerStatusPing.toBuf` | BOTH | 1.0.23 | 4.2-5.8 → 0.14-0.20 ms per ping |
| [`forge_plain_translation_format`](#forge_plain_translation_format) | `ForgeI18n.parseFormat` | BOTH | 1.0.23 | formatter skipped for 85,518 of 88,886 strings |

Every switch fingerprints the Forge 47.4.16 methods it touches; another Forge build within 47.x is left untouched with one `WARN`.

---

### forge_render_layer_memo

**Since:** 1.0.23 · **Side:** CLIENT · **Mixins:** [`RenderLayerMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/RenderLayerMemoMixin.java), [`BlockRenderLayerMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/BlockRenderLayerMemoMixin.java) · **Helper:** [`bons.furious.patch.forge.RenderLayerMemo`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/forge/RenderLayerMemo.java)
**Patched:** `net.minecraft.client.renderer.ItemBlockRenderTypes.getRenderLayers` and `setRenderLayer`; Oculus' `MixinItemBlockRenderTypes` and `WorldRenderingSettings` block-type ids

**What upstream did.** Chunk meshing asks for the render layers of every block it meshes, which looked the block up in the shader pack's map (Oculus) and then in Forge's map, both through the block's registry delegate and a hash lookup.

**What the patch does.** For every block except leaves the answer depends only on the block, the shader pack's map (replaced on every shader reload) and Forge's map (fixed after loading), so each block remembers it together with those inputs and reuses it while they are unchanged; otherwise the original method runs, with Oculus' and Embeddium's hooks in it (the mixin is a MixinExtras `@WrapMethod`, so those hooks stay in place). Leaves always ask, because their answer follows the leaves-quality setting. The memo stays off, with one log line, if another mod hooks this class. An earlier design that replaced the method crashed with Embeddium at startup (Embeddium redirects the fancy-leaves read inside it) and was dropped before release.

**What stays the same.** The layer set: in game 1,109,161 block states identical with the memo on and off, also after a fancy-graphics toggle and a shader reload; 20,757 blocks remembered, 180 leaves blocks always ask.

**Measured.** 50 ns instead of 122 ns per call; the lookup was 11.7-13.9 % of chunk meshing in review 8.

---

### forge_status_ping_channel_groups

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`StatusPingChannelGroupsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/StatusPingChannelGroupsMixin.java) · **Helper:** [`bons.furious.patch.forge.StatusPingChannels`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/forge/StatusPingChannels.java)
**Patched:** `net.minecraftforge.network.ServerStatusPing.toBuf` and `getChannelsForMod`

**What upstream did.** Writing the mod list of a server-list ping scanned the whole network channel map once per mod.

**What the patch does.** The channels are grouped by mod in one pass at the start of each ping, in the same order, and every mod takes its group from there.

**What stays the same.** The bytes sent: in game the ping bytes were identical with the groups on and off (16,336 bytes, 550 mods, 234 channels).

**Measured.** 4.2-5.8 → 0.14-0.20 ms per ping offline (440 mods, 900 channels).

---

### forge_plain_translation_format

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`PlainTranslationFormatMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/PlainTranslationFormatMixin.java) · **Helper:** [`bons.furious.patch.forge.PlainTranslation`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/forge/PlainTranslation.java)
**Patched:** `net.minecraftforge.common.ForgeI18n.parseFormat`

**What upstream did.** Every translation string went through a freshly parsed `MessageFormat`.

**What the patch does.** A string with no `{`, `}` or apostrophe has no placeholder and no quoting, so the formatter returns it unchanged; it is now returned directly. Strings with any of those characters are formatted exactly as before.

**What stays the same.** The formatted text: in game all 85,518 plain templates among the pack's 88,886 translations format identically (compared with Forge's own formatter); the 2,607 malformed ones throw exactly as before.

**Measured.** The formatter was 2.3 % of integrated-server allocation in review 8.
