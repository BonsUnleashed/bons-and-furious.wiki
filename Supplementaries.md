# Supplementaries

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Supplementaries 1.20-3.1.41** (mod id `supplementaries`), all server-side: held maps remember per block whether a pixel gets a tinted colour instead of testing up to five block tags for every pixel, chunks sent to a player queue the antique ink sync only for block entities that carry antique ink, and enderman skulls skip the look rays that cannot reach them. Map colours, signs and the skulls' watched state and redstone power are the same as before. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`supplementaries_map_tint_memo`](#supplementaries_map_tint_memo) | Supplementaries 1.20-3.1.41 | SERVER | 1.0.49 | opt |
| [`supplementaries_sign_ink_sync_filter`](#supplementaries_sign_ink_sync_filter) | Supplementaries 1.20-3.1.41 | SERVER | 1.0.49 | opt |
| [`supplementaries_skull_watch_precheck`](#supplementaries_skull_watch_precheck) | Supplementaries 1.20-3.1.41 | SERVER | 1.0.49 | opt |

---

### supplementaries_map_tint_memo

**Since:** 1.0.49 · **Target:** Supplementaries 1.20-3.1.41 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`ColorDataTintMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/supplementaries_lean/ColorDataTintMemoMixin.java), [`BlockMapTintSlotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/supplementaries_lean/BlockMapTintSlotMixin.java), [`HolderReferenceTagsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/supplementaries_lean/HolderReferenceTagsAccessor.java)

**Supplementaries' map tint lookup remembered per block.** For every map pixel a held map updates (about a thousand per tick for each player holding an unlocked map), Supplementaries works out whether the block there gets a tinted colour by testing up to five block tags. With this on the answer is remembered per block together with the block's tag set; a tag reload gives every block a new tag set and the answer is worked out again, so every pixel gets exactly the colour it got before.

**Idea:** Collections Of Optimizations (supplementaries.memoMapTintLookup), idea text only

With Collections Of Optimizations: COO's supplementaries.memoMapTintLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 19.0-25.8 -> 8.3-8.5 ns per map pixel (three runs, ten terrain blocks); the same answer for all 1,003 blocks over eight rounds of random tag bindings (Ryzen 9 3900X)

---

### supplementaries_sign_ink_sync_filter

**Since:** 1.0.49 · **Target:** Supplementaries 1.20-3.1.41 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`SignInkSyncFilterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/supplementaries_lean/SignInkSyncFilterMixin.java), [`CapabilityProviderValidAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/supplementaries_lean/CapabilityProviderValidAccessor.java)

**Supplementaries' antique ink sync queued for signs only.** For every block entity of every chunk sent to a player, Supplementaries queues a server task that later asks the block entity for antique ink, which only signs can carry. With this on, that question is asked while the chunk is sent; when the block entity has no antique ink, no task is queued, since the task would have done nothing. Signs and anything that does carry antique ink keep the mod's own path.

**Idea:** Collections Of Optimizations (supplementaries.skipNonSignCapSync), idea text only

**Measured:** 180.6 -> 11.1 ns and 104 -> 32 bytes per block entity sent (the packet entry plus the run of the queued task); eight block entity cases agree with the switch off and on (Ryzen 9 3900X)

---

### supplementaries_skull_watch_precheck

**Since:** 1.0.49 · **Target:** Supplementaries 1.20-3.1.41 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`EndermanSkullWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/supplementaries_lean/EndermanSkullWatchMixin.java)

**Enderman skulls skip look rays that cannot reach them.** Every tick each Supplementaries enderman skull casts a 64-block look ray for every player within 20 blocks to see whether that player is looking at it. With this on, a ray whose path cannot touch the skull's block is not cast when every chunk it crosses is loaded, since it could never report the skull. Skulls on Valkyrien Skies ships and rays into unloaded chunks are cast as before, so watched state and redstone power are the same. Exact variant: a skipped ray's block reads no longer refresh the server's last-chunk lookup cache.

**Idea:** Collections Of Optimizations (supplementaries.leanEndermanSkullWatch), idea text only

With Collections Of Optimizations: COO's supplementaries.leanEndermanSkullWatch makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 1,050 -> 400 ns per skipped ray (64 blocks through air, chunk checks included); 1,000,000 random and edge placements: no ray that reaches the skull's block is ever skipped (Ryzen 9 3900X)
