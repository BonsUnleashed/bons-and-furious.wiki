# Forge

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Sixteen controls patch **Forge 47.4.28** (47.4.16 too) itself (the loader's own classes, not a mod). Five are pure equivalences on both sides (since 1.0.36 also level.dat saves that reuse unchanged registry snapshots); the render-layer memo is client-only and also covers the hook Oculus adds to the same method, and `forge_custom_payload_heap_copy` fixes a memory leak on clients that are connected to a server. Since 1.0.45 the client's mod resources are listed only from the mod files that have a namespace; since 1.0.46 registry holder lists grow in powers of two, and one control adds the table in which three capability controls of other mods keep their answers. Since 1.0.49 (tested on 47.4.28) listeners of tick events and world render stages that would return at once (most start with a test such as "only at the end of the tick") are not called, and every other listener runs in the same order with the same result. A trade-off that ships switched off answers a request to remove an effect an entity does not have at once, without Forge's removal event, so mods listening for removals no longer hear about such effects. Since 1.1.3 a mod's resource files are found through an index, the numbers of the block states are kept when a world opens with the same ones, and the texture names of worn armour are kept. Since 1.1.4 the busiest events call their listeners directly instead of walking a list; that needs Forge's event library 6.2.33 (Forge 47.4.16 and 47.4.28), and with Forge 47.4.13 and older it stays off. Four of these controls stand down on Forge 47.4.24 to 47.4.27, which make the same changes (several from our pull requests), and keep working on older builds. Forge is LGPL-2.1; none of its code is carried, the mixins hold only our own code and call the original methods.

| Key | Patched | Side | Since | Result |
|---|---|---|---|---|
| [`forge_render_layer_memo`](#forge_render_layer_memo) | `ItemBlockRenderTypes.getRenderLayers` (with Oculus 1.8.0's hook) | CLIENT | 1.0.23 | 122 → 50 ns per call |
| [`forge_status_ping_channel_groups`](#forge_status_ping_channel_groups) | `ServerStatusPing.toBuf` | BOTH | 1.0.23 | 4.2-5.8 → 0.14-0.20 ms per ping |
| [`forge_plain_translation_format`](#forge_plain_translation_format) | `ForgeI18n.parseFormat` | BOTH | 1.0.23 | formatter skipped for 85,518 of 88,886 strings |
| [`forge_object_holder_pass_index`](#forge_object_holder_pass_index) | `GameData, ObjectHolderRegistry` | BOTH | 1.0.29 | about 150 → 2.5 ns per holder at start-up |
| [`forge_status_ping_memo`](#forge_status_ping_memo) | `ServerStatusPing` | BOTH | 1.0.29 | 4.5 → 0.15 ms per status update with 440 mods |
| [`forge_custom_payload_heap_copy`](#forge_custom_payload_heap_copy) | `ClientboundCustomPayloadPacket` | BOTH | 1.0.32 | fix: mod packets no longer leave direct memory behind on a connected client |
| [`forge_registry_snapshot_reuse`](#forge_registry_snapshot_reuse) | `ForgeHooks, RegistryManager` | BOTH | 1.0.36 | registry part of a level.dat save 95 → 17 ms (480-mod world) |
| [`forge_mod_resources_namespace_index`](#forge_mod_resources_namespace_index) | `DelegatingPackResources, PathPackResources` | CLIENT | 1.0.45 | client: 186.1 → 26.9 ms for 8,820 asset listings |
| [`forge_capability_handle_layer`](#forge_capability_handle_layer) | `CapabilityProvider` | BOTH | 1.0.46 | needed by three capability controls; no cost by itself |
| [`forge_registry_wrapper_growth`](#forge_registry_wrapper_growth) | `NamespacedWrapper, NamespacedDefaultedWrapper` | BOTH | 1.0.46 | 421 → 12 ms per pass over 41 registries |
| [`forge_absent_effect_remove_skip`](#forge_absent_effect_remove_skip) | `LivingEntity` | BOTH | 1.0.49 | 47.67 → 4.84 ns and 104 → 0 bytes per removal of an absent effect (6 listeners) |
| [`forge_listener_prologue_guard`](#forge_listener_prologue_guard) | `ForgeEventFactory, ForgeHooks` | BOTH | 1.0.49 | living entity tick 933.6 → 722.0 ns per entity (139 listeners), client tick 1,031.6 → 910.3 ns per post (136 listeners) |
| [`forge_armor_texture_path`](#forge_armor_texture_path) | `HumanoidArmorLayer` | CLIENT | 1.1.3 | 373 → 42 ns per texture question |
| [`forge_delegating_resource_index`](#forge_delegating_resource_index) | `DelegatingPackResources, PathPackResources` | CLIENT | 1.1.3 | 307 → 1.2 ms for 7,590 file names |
| [`forge_snapshot_same_state_ids`](#forge_snapshot_same_state_ids) | `GameData$ClearableObjectIntIdentityMap, GameData$BlockCallbacks` | BOTH | 1.1.3 | 401 → 7.6 ms with 4 million block states |
| [`forge_event_direct_calls`](#forge_event_direct_calls) | `ForgeGui, ForgeHooksClient` | BOTH | 1.1.4 | 83 → 18 ns per listener; 3-5.5 % less work per frame |

Every switch fingerprints the Forge 47.4.16 methods it touches; another Forge build within 47.x is left untouched with one `WARN`.

---

### forge_render_layer_memo

**Since:** 1.0.23 · **Side:** CLIENT · **Mixins:** [`RenderLayerMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/RenderLayerMemoMixin.java), [`BlockRenderLayerMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/BlockRenderLayerMemoMixin.java) · **Helper:** [`bons.furious.patch.forge.RenderLayerMemo`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/forge/RenderLayerMemo.java)
**Patched:** `net.minecraft.client.renderer.ItemBlockRenderTypes.getRenderLayers` and `setRenderLayer`; Oculus' `MixinItemBlockRenderTypes` and `WorldRenderingSettings` block-type ids

**What upstream did.** Chunk meshing asks for the render layers of every block it meshes, which looked the block up in the shader pack's map (Oculus) and then in Forge's map, both through the block's registry delegate and a hash lookup.

**What the patch does.** For every block except leaves the answer depends only on the block, the shader pack's map (replaced on every shader reload) and Forge's map (fixed after loading), so each block remembers it together with those inputs and reuses it while they are unchanged; otherwise the original method runs, with Oculus' and Embeddium's hooks in it (the mixin is a MixinExtras `@WrapMethod`, so those hooks stay in place). Leaves always ask, because their answer follows the leaves-quality setting. The memo stays off, with one log line, if another mod hooks this class. An earlier design that replaced the method crashed with Embeddium at startup (Embeddium redirects the fancy-leaves read inside it) and was dropped before release.

**What stays the same.** The layer set: in game 1,109,161 block states identical with the memo on and off, also after a fancy-graphics toggle and a shader reload; 20,757 blocks remembered, 180 leaves blocks always ask.

**Measured.** 50 ns instead of 122 ns per call; the lookup was 11.7-13.9 % of chunk meshing in review 8.

**Fixed in 1.1.4.** With Lionfish API installed this control had switched itself off, because it took `lionfishapi_fluid_render_event_gate`, another control of this mod, for a change by a foreign mod. It works again.

---

### forge_status_ping_channel_groups

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`StatusPingChannelGroupsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/StatusPingChannelGroupsMixin.java) · **Helper:** [`bons.furious.patch.forge.StatusPingChannels`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/forge/StatusPingChannels.java)
**Patched:** `net.minecraftforge.network.ServerStatusPing.toBuf` and `getChannelsForMod`

**What upstream did.** Writing the mod list of a server-list ping scanned the whole network channel map once per mod.

**What the patch does.** The channels are grouped by mod in one pass at the start of each ping, in the same order, and every mod takes its group from there.

**What stays the same.** The bytes sent: in game the ping bytes were identical with the groups on and off (16,336 bytes, 550 mods, 234 channels).

**Measured.** 4.2-5.8 → 0.14-0.20 ms per ping offline (440 mods, 900 channels).

**Since 1.0.46.** Forge 47.4.26 and newer group the channels by mod the same way (Forge pull request 10893), so on those builds this control stands down with one `INFO` line (`fixed upstream in forge 47.4.26, stands down`). On older builds it works as before.

---

### forge_plain_translation_format

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`PlainTranslationFormatMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge/PlainTranslationFormatMixin.java) · **Helper:** [`bons.furious.patch.forge.PlainTranslation`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/forge/PlainTranslation.java)
**Patched:** `net.minecraftforge.common.ForgeI18n.parseFormat`

**What upstream did.** Every translation string went through a freshly parsed `MessageFormat`.

**What the patch does.** A string with no `{`, `}` or apostrophe has no placeholder and no quoting, so the formatter returns it unchanged; it is now returned directly. Strings with any of those characters are formatted exactly as before.

**What stays the same.** The formatted text: in game all 85,518 plain templates among the pack's 88,886 translations format identically (compared with Forge's own formatter); the 2,607 malformed ones throw exactly as before.

**Measured.** The formatter was 2.3 % of integrated-server allocation in review 8.

**Since 1.0.46.** Forge 47.4.25 and newer return a plain translation template the same way (Forge pull request 10894), so on those builds this control stands down with one `INFO` line (`fixed upstream in forge 47.4.25, stands down`). On older builds it works as before.

---

### forge_object_holder_pass_index

**Since:** 1.0.29 · **Target:** Forge 47.4.16 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`HolderPassGameDataMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_holders/HolderPassGameDataMixin.java), [`HolderPassRegistryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_holders/HolderPassRegistryMixin.java), [`RegistryObjectAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_holders/RegistryObjectAccessor.java), [`RegistryObjectHandlerAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_holders/RegistryObjectHandlerAccessor.java)

**Forge: after each registry is registered at startup, only that registry's object holders are updated.** At startup Forge registers about 300 registries one after another, and after each one it walks every object holder of every mod (about 100,000 in this pack, one per registered block, item, sound and so on) to update the few that belong to that registry. Each holder remembers which registry it belongs to, so the walk now keeps one list of the holders in Forge's own order and, for each registry, calls just the holders of that registry (plus any holder of an unknown kind, and each holder once more until its first registry check has run). The same holders are updated in the same order with the same errors; the list is rebuilt whenever a holder is added or removed. Forge 47.4.27 and newer keep object holders per registry themselves (Forge PR 10899); there this switch stands down.

**Measured:** offline on Forge's own classes, 178 registry passes compared with the switch off and on from the same state (holders updated, errors and their order, a holder added mid-pass) were identical on both sides; 300 passes over 103,000 holders took 4.2-4.6 s -> 76 ms (about 150 -> 2.5 ns per holder). In this pack's profiles the walk was 7% of the dedicated server's startup thread (about 1.1 s) and 2.7% of the client's (about 1.5 s).

**Fixed in 1.0.49.** From 1.0.40 to 1.0.48.1, with Forge before 47.4.27 (where this control applies), it kept a closed single-player world's whole server in memory until the next world started. It now remembers only the object-holder calls of Forge's registry pass, the ones it works on, and answers every call as before.

---

### forge_status_ping_memo

**Since:** 1.0.29 · **Target:** Forge 47.4.28 (47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ServerStatusPingMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_status/ServerStatusPingMemoMixin.java)

**Forge: the mod and channel part of the server-list status is reused while it is unchanged.** The server-list status carries every mod and network channel in a packed string. Forge rebuilt that string from scratch on every status update (comparing every mod with every channel), every 5 seconds normally and every tick while Chunk Pregenerator shows its progress in the server list. The mod list cannot change in a running game, so the last result is reused when the mods and channels, in the same order, are the same as last time; anything else is rebuilt.

**Measured:** offline on Forge's own class, the status text came out identical for pack-sized, truncated, reordered, changed and empty mod lists; 4.5 ms -> 0.15 ms per status update with 440 mods. During a pregeneration it was 16.6% of the dedicated server thread. On Forge 47.4.28 (556 mods, which already groups the channels) 0.36 -> 0.14 ms per status update.

---

### forge_custom_payload_heap_copy

**Since:** 1.0.32 · **Target:** Forge 47.4.16 (Minecraft 1.20.1) · **Side:** BOTH · **Kind:** fix

**Mixin:** [`CustomPayloadHeapCopyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_payload/CustomPayloadHeapCopyMixin.java)

**Forge: mod network packets no longer leave a direct memory buffer behind on the client.** When a client is connected to a server, every packet a mod sends through Forge's network channels is copied once for Forge's network event, and that copy, a pooled direct buffer, is never released, so memory outside the Java heap grows with every mod packet until the game is closed. The copy is now an ordinary heap buffer with the same bytes, positions and sizes, which the garbage collector frees like any other object. Singleplayer does not take this path. Forge 47.4.24 and newer make the same change; there this switch does not apply.

**Idea:** Forge issue 10861 and the Forge 47.4.24 change log, idea text only

**Measured:** on the transformed packet class, 20,000 packets (decoded from pooled direct network buffers and built from heap data, empty to 40 KB) gave the same bytes, positions, capacity and maximum capacity as the original copy. 5,000 copies of 2 KB packets kept the way Forge's event keeps them: pooled direct memory +8 MiB with the original copy, +0 with the switch.

**Since 1.0.46.** Forge 47.4.24 and newer make their own heap copy of a packet payload, so on those builds this control stands down with one `INFO` line (`fixed upstream in forge 47.4.24, stands down`). On older builds it works as before.

---

### forge_registry_snapshot_reuse

**Since:** 1.0.36 · **Target:** Forge 47.4.28 (47.4.16 has the same code) · **Side:** BOTH (every world save of a server, incl. the integrated one) · **Kind:** opt

**Mixins:** [`ForgeHooksSnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_registry_snapshot/ForgeHooksSnapshotMixin.java), [`ForgeRegistrySnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_registry_snapshot/ForgeRegistrySnapshotMixin.java)

**Forge: level.dat saves reuse unchanged registry snapshots.** Every world save writes Forge's registry id table into level.dat, and Forge first rebuilds a sorted snapshot of every saved registry (about 65,000 entries in a 480-mod pack) although it almost never changes between saves. Each registry now compares everything that snapshot is made from (every id with its name, in order, the aliases, the blocked ids and the overrides) with the last save; when all of it is equal, the snapshot built then is used again, and Forge's own code still writes it into level.dat. Any change to a registry rebuilds its snapshot on that save, so the file comes out exactly the same. Snapshots sent to joining players are always built fresh.

**Idea:** Shinoyuki-BetterAutoSave (cacheRegistrySnapshot), idea text only; unlike it, every input is compared on every save, so there is no window in which a changed registry could be written from an old snapshot

**Measured:** the registry part of a level.dat save 95 -> 17 ms (Core Ultra 9 285K, the registries of a 480-mod world); 400 save pairs with random registry changes (added, removed, swapped and moved ids, renames, aliases, blocked ids, overrides) gave byte-identical level.dat data, and every changed registry was rebuilt.

---

### forge_mod_resources_namespace_index

**Since:** 1.0.45 · **Target:** Forge 47.4.28 (47.4.16 too) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`DelegatingPackResourcesIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_mod_resources_index/DelegatingPackResourcesIndexMixin.java)

**mod_resources lists a namespace only in the mod files that have it.** The client's "mod_resources" resource pack (all mod jars' assets) asks every mod file to list each namespace and folder of a resource reload, although Forge already keeps the list of mod files that declare each namespace: 619 mod files x 441 asset namespaces = 272,979 calls per folder here, 537 of them useful. It now asks only those mod files (Forge's own list: same order, same arguments, same output). A mod file cannot list anything outside the namespaces it declares, so the result is identical. Invalid paths, undeclared namespaces, packs with other kinds of delegates and untested mixins of other mods on these classes keep Forge's loop. Client only: servers give every mod its own data pack and have no mod_resources pack.

**Idea:** Collections Of Optimizations (skip absent pack namespaces), idea text only; doing it in mod_resources: ours

**Measured** (Core Ultra 9 285K, client mods with ModernFix): one sweep of 8,820 asset listings 186.1 ms -> 26.9 ms (about 60x without ModernFix); 57,672 listings over the client mods identical with and without ModernFix (0 mismatches)

---

### forge_capability_handle_layer

**Since:** 1.0.46 · **Target:** Forge 47.4.28 (47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CapabilityProviderCallerStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/CapabilityProviderCallerStateAccessor.java), [`LivingEntityCallerHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/LivingEntityCallerHandlesMixin.java), [`LevelCallerHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/LevelCallerHandlesMixin.java)

**Forge: a table on every living entity where kept capability answers are stored.** Needed by spawn_capability_handles, botania_capability_handles and clanginghowl_capability_handles; it does nothing by itself. Every living entity gets one empty reference field, filled the first time one of those switches keeps an answer for it. With this switch off the three switches change nothing.

**Idea:** ours

**Measured:** no cost by itself (one null reference per living entity).

---

### forge_registry_wrapper_growth

**Since:** 1.0.46 · **Target:** Forge 47.4.28 (47.4.16 has the same code) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`WrapperGrowthMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_registry_wrapper/WrapperGrowthMixin.java)

**Forge registry holder lists grow in powers of two.** Every registration Forge hands to its registry wrapper (NamespacedWrapper.onAdded) resized the wrapper's holder list to exactly one more slot, which copies the whole list: about n*n/2 copies for a registry of n entries (32,810 items and 22,997 blocks here; 8 % of the boot allocation on both sides). Just before that resize the list's room is now raised to the next power of two; Forge's resize call itself is unchanged, so the list has the same size and the same holders after every registration. Only the length of its private backing array differs, which nothing reads.

**Idea:** NeoForge PR #279 (the same fix for vanilla's registry only), idea text only

**Measured:** one pass over the pack's 41 saved registries 421 ms -> 12 ms; item registry 7,307 ns and 65,882 B -> 231 ns and 184 B per registration (this PC, 5900X, workers busy; Forge 47.4.28 with ModernFix 5.27.89 and Aquamirae mixins applied)

**Fixed in 1.1.0.1.** ModernFix 5.28.8 and later make the same change to these lists with a redirect of the same call (ModernFix's `mojang_registry_size`, on by default). When ModernFix's patch was applied first, Mixin refused this control's patch and the game stopped while Forge built its registries (`Specified index 0 for @ModifyArg is invalid`). The control now steps aside while ModernFix's patch is on, with one log line, and ModernFix's copy grows the lists. With 1.0.46 to 1.1.0, `forge_registry_wrapper_growth=false` avoids the crash.

---

### forge_absent_effect_remove_skip

**Since:** 1.0.49 · **Target:** Forge 47.4.28 · **Side:** BOTH · **Kind:** change

**Mixin:** [`LivingEntityAbsentEffectRemoveMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/effect_remove_skip/LivingEntityAbsentEffectRemoveMixin.java)

**Removing an effect an entity does not have skips the removal event.** Asking an entity to drop an effect it does not have still posts Forge's effect-removal event to every listening mod and allocates it, then finds nothing to remove. Some mods do this for every mob very often (Skarrier's Mobs' Resisteel Sword strips an effect from everything around it every 30 ticks; its older version did it every tick). With the switch on, such a call answers "nothing removed" at once, as it does today, without the event. Entities whose class removes effects in its own way always take the stock path.

**Trade-off** (off by default): mods listening for effect removals no longer hear about effects the entity did not have; removals of effects it has are announced exactly as before.

**Idea:** Collections Of Optimizations (skarriermobs.leanResisteelSwordScan), idea text only; ours works for every caller

**Measured:** 47.67 -> 4.84 ns and 104 -> 0 bytes per removal of an absent effect with 6 listeners, Core Ultra 9 285K; 252,662 checks: same answers and effect maps, the listener lost exactly the events of absent effects.

**Ships switched off.** Set the key to `true` to use it.

---

### forge_listener_prologue_guard

**Since:** 1.0.49 · **Target:** Forge 47.4.28 (eventbus 6.2.33) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ForgeEventFactoryPostMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_listener_guard/ForgeEventFactoryPostMixin.java), [`ForgeHooksPostMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_listener_guard/ForgeHooksPostMixin.java), [`ForgeHooksClientPostMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_listener_guard/ForgeHooksClientPostMixin.java)

**Forge event listeners that would return at once are not called.** Forge hands every tick phase, every level, player and living entity tick and every world render stage to every listener of that event, and most listeners start with a test such as "only at the end of the tick", "only in this render stage" or "only for my own mobs" and return at once otherwise. Each listener's opening instructions are read once from its class file; a listener whose test shows that it would return straight away on this event (it reads only final fields of the event) is left out, and every other listener runs in the same order, with the same event, exceptions and result. Lambda listeners, listeners of classes another mod changed and every listener at a hook another mod also changes are always called.

**Idea:** Collections Of Optimizations (vanilla.guardedEvents), idea text only

With Collections Of Optimizations: COO's vanilla.guardedEvents makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** living entity tick with 139 listeners (51 that can be left out) 933.6 -> 722.0 ns per entity (-22.7 %), client tick with 136 listeners (74) 1031.6 -> 910.3 ns per post (-11.8 %), no extra allocation (Core Ultra 9 285K)

---

### forge_armor_texture_path

**Since:** 1.1.3 · **Target:** Forge 47.4.28 (47.4.16 too) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`HumanoidArmorLayerNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_armor_texture_path/HumanoidArmorLayerNameMixin.java)

**Forge: worn armour no longer builds its texture name every frame.** For every armour piece on every mob and player, and once more for the dyed layer, Forge puts the texture name together with a slow text formatter in every frame. The switch keeps each finished name and hands it out again for the same material, layer and overlay. The item is still asked for its own texture every time, so mods that change armour textures keep working.

**Idea:** Collections Of Optimizations (forge.armorTexturePathCache), idea text only; the code is ours

**Measured:** outside the game, one question for a texture: vanilla armour 373 -> 42 ns and 771 -> 35 bytes, armour of mods 397 -> 104 ns and 907 -> 147 bytes (Ryzen 9 3900X); 206 -> 33 ns and 214 -> 58 ns (Core Ultra 9 285K). 156,000 questions answered the same as before.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `forge.armorTexturePathCache` is on, with one log line, because both make the same change. The rule comes from its patch list and option texts; the two mods were not run together.

---

### forge_delegating_resource_index

**Since:** 1.1.3 · **Target:** Forge 47.4.28 mod resources (DelegatingPackResources.getResource) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`DelegatingResourceLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_delegating_index/DelegatingResourceLookupMixin.java), [`ModFilePackInvoker`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_delegating_index/ModFilePackInvoker.java)

**Mod resources looked up by an index of the mod files.** Forge puts the resources of all mods in one pack. To find one file it asks every mod that has files under the same name (for "minecraft" that is dozens of mods), one after another, and a file that no mod has costs a question to all of them. With the switch the file names of those mods are read once, and Forge asks only the mods that have the file, in Forge's order. The mod that answers still serves the file. Packs that are not plain mod files are always asked.

**Idea:** Collections Of Optimizations (vanilla.indexDelegatingPacks), idea text only; the code is ours

**Measured:** outside the game with the 638 mod files of our test client, the 7,590 file names of Minecraft's own assets asked once on one thread, Ryzen 9 3900X: 649 -> 1.3 ms with Forge alone, 307 -> 1.2 ms with ModernFix and Fusion (Core Ultra 9 285K: 342 -> 1 ms and 141 -> 0.9 ms), plus 12 to 25 ms once to read the file names. 660,000 lookups of right and wrong names with and without the switch, and 817,520 on eight threads: the same file or the same "not there" every time.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `vanilla.indexDelegatingPacks` is on, with one log line, because both change the same call and only one of them can. The rule comes from its patch list and option texts; the two mods were not run together.

---

### forge_snapshot_same_state_ids

**Since:** 1.1.3 · **Target:** Minecraft Forge 47.4.28 for 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BlockCallbacksBakeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_state_ids/BlockCallbacksBakeMixin.java), [`IdMapperContentAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_state_ids/IdMapperContentAccessor.java), [`StateIdMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_state_ids/StateIdMapMixin.java)

**Forge: the table of block state numbers is not emptied and filled again when it comes out the same.** When a world is opened, a server is joined or a world is left, Forge puts its registries in the order that world or server uses. For blocks it also empties the table that gives every block state of the game its number and adds every state again, even though in the usual case each one gets the number it already had. The old table is now set aside, and while Forge adds the states again each one is compared with the one that had that number. When all of them match, the old table is taken back; at the first difference the table is filled as before. The rest of Forge's registry work runs unchanged.

**Idea:** Collections Of Optimizations (vanilla.skipIdenticalRegistrySnapshot), idea text only; the code is ours and leaves far less out

**Measured:** 3,000 steps of a random history (worlds opened with the same and with changed blocks, refills that stop with an error, other code adding and removing states) gave the same table as Forge after every step. Emptying and refilling (Core Ultra 9 285K): 85.6 ms before and 2.1 ms after with 1 million states, 401 ms and 7.6 ms with 4 million. In a recording of our pack opening a world this was 1.2 of the 5.4 seconds Forge spent on its registries; the other 4.2 seconds stay.

---

### forge_event_direct_calls

**Since:** 1.1.4 · **Target:** Forge 47.4.28 (eventbus 6.2.33) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ForgeGuiDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_listener_guard/ForgeGuiDirectMixin.java), [`ForgeHooksClientDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_listener_guard/ForgeHooksClientDirectMixin.java), [`ForgeHooksDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_listener_guard/ForgeHooksDirectMixin.java), [`ForgeEventFactoryDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/forge_listener_guard/ForgeEventFactoryDirectMixin.java)

**Forge's busiest events call their listeners directly.** Forge walks a list for every event and reaches each listener through two in-between calls. In a large pack that walk alone costs several percent of a frame: the HUD posts two events for every HUD element in every frame, each to dozens of listeners. With the switch the list of a busy event is written out once as code that calls the listeners one after the other. The same listeners run in the same order, with the same event, the same tests, exceptions and result. When a mod adds or removes a listener, Forge's own loop runs again until the new list has proven busy too. Covers ticks, render stages, the HUD, camera, fog, field of view, movement input, attacks, breathing, jumps, targets, game events, despawning, capabilities and tracking.

**Idea:** ours

**Measured:** switched off and on every 1.2 seconds in the running game (this pack, about 520 mods, 1920x1080, a Core Ultra 9 285K with an RTX 4090), 57 pairs at a large base and 28 beside a ship: a frame took 4.4 % and 5.5 % less work (standard error 1.2 and 1.5) and a server tick 6.6 % and 7.1 % less CPU time (1.6 and 2.3). On a Ryzen 9 3900X, four pairs: 2.9 % and 6.5 %. Test harness, 48 listeners with cold caches: 18 instead of 83 nanoseconds per listener. Runs that compared both ways checked 10 million event posts and found 0 differences.

**Which Forge.** It needs Forge's event library 6.2.33, which Forge 47.4.16 and 47.4.28 have. With Forge 47.4.13 and older it stays off.
