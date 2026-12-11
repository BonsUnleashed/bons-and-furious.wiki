# FTB Chunks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **FTB Chunks 2001.3.8** (mod id `ftbchunks`), all client-side: map region saves write their pixels straight into the images, giving byte for byte the same files without 1.3 million single-pixel calls on the render thread, and each minimap rebuild uploads its texture in at most four rectangles instead of 225 pieces, looks each map region up once, and holds its uploads back while the minimap is hidden (FTB Chunks hides it by default next to Xaero's Minimap, JourneyMap or VoxelMap). One is a trade-off that ships switched off: FTB Chunks stops recording terrain into its map, so its minimap, large map and claim screen show only what was recorded before, while claims, force-loading and waypoints keep working. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`ftbchunks_hidden_minimap_upload_defer`](#ftbchunks_hidden_minimap_upload_defer) | FTB Chunks 2001.3.8 | CLIENT | 1.0.49 | opt |
| [`ftbchunks_map_writing_off`](#ftbchunks_map_writing_off) | FTB Chunks 2001.3.8 | CLIENT | 1.0.49 | change |
| [`ftbchunks_minimap_region_memo`](#ftbchunks_minimap_region_memo) | FTB Chunks 2001.3.8 | CLIENT | 1.0.49 | opt |
| [`ftbchunks_minimap_upload_coalesce`](#ftbchunks_minimap_upload_coalesce) | FTB Chunks 2001.3.8 | CLIENT | 1.0.49 | opt |
| [`ftbchunks_region_write_direct`](#ftbchunks_region_write_direct) | FTB Chunks 2001.3.8 | CLIENT | 1.0.49 | opt |

---

### ftbchunks_region_write_direct

**Since:** 1.0.49 · **Target:** FTB Chunks 2001.3.8 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`RegionWriteDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ftbchunks_c49/RegionWriteDirectMixin.java)

**FTB Chunks map regions copied into their images directly.** Every time FTB Chunks saves a map region (every minute while exploring, when the pause menu opens, when an unused region is released and for every modified region at logout) it copies the region into five 512 x 512 images on the render thread with 1.3 million single-pixel setRGB calls. Each pixel is now stored straight into the image's own pixel array, exactly the value setRGB stores, so the saved region files are byte for byte the same.

**Idea:** Collections Of Optimizations (ftbchunks.fastRegionWrite), idea text only

With Collections Of Optimizations: COO's ftbchunks.fastRegionWrite makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a region save's render-thread part 12.12 -> 3.35 ms and 36.7 -> 5.2 MB allocated (12 modified chunks, median of 7 alternating JVM rounds, 3.6x); all 4,294,967,296 pixel values of both image types stored exactly as setRGB stores them; Ryzen 9 3900X

---

### ftbchunks_map_writing_off

**Since:** 1.0.49 · **Target:** FTB Chunks 2001.3.8 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`MapWritingOffMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ftbchunks_c49/MapWritingOffMixin.java)

**FTB Chunks stops recording terrain into its map.** FTB Chunks maps every chunk the client receives and re-maps every chunk with changed blocks on its map thread, re-renders the region image, rebuilds the minimap and saves the region again. With this switch on it records nothing new.

**Trade-off** (off by default): FTB Chunks' minimap, large map and claim screen keep showing only what was recorded before (new areas stay blank, changed blocks keep their old look); claims, force-loading and waypoints work as before.

**Idea:** Collections Of Optimizations (ftbchunks.disableMapWriting), idea text only

With Collections Of Optimizations: COO's ftbchunks.disableMapWriting makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** every region the map updates costs 12.1 ms on the render thread and 168 ms of PNG encoding on FTB Chunks' map thread at its next save (Ryzen 9 3900X), plus the chunk mapping and region re-render before it; with the switch on the chunk tasks that start this are dropped

**Ships switched off.** Set the key to `true` to use it.

---

### ftbchunks_minimap_upload_coalesce

**Since:** 1.0.49 · **Target:** FTB Chunks 2001.3.8 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`MinimapUploadCoalesceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ftbchunks_minimap_c49/MinimapUploadCoalesceMixin.java)

**FTB Chunks' minimap uploaded in a few rectangles.** Whenever FTB Chunks rebuilds its minimap texture (most frames while chunks stream in, and at every chunk border) it uploads the 15 x 15 chunk window as 225 separate 16 x 16 pieces of 7 GL calls each. The window is now uploaded as at most four rectangles, one per map region, from the same pixels with the same settings, so the texture is byte for byte the same and the GL state afterwards is too.

**Idea:** Collections Of Optimizations (ftbchunks.coalesceMinimapUploads), idea text only

With Collections Of Optimizations: COO's ftbchunks.coalesceMinimapUploads makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** one minimap rebuild with four map regions in view 218.2 -> 34.5 us on the render thread (6.3x; with the other two minimap switches 218.9 -> 7.2 us while hidden, 217.3 -> 30.6 us while shown); Ryzen 9 3900X with an RTX 3080, median of 7 alternating JVM rounds

---

### ftbchunks_minimap_region_memo

**Since:** 1.0.49 · **Target:** FTB Chunks 2001.3.8 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`MinimapRegionMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ftbchunks_minimap_c49/MinimapRegionMemoMixin.java)

**FTB Chunks' minimap rebuild looks each map region up once.** Each minimap rebuild asks for the map region and its image once per chunk tile: 450 locked lookups for at most four regions, and each one can wait while FTB Chunks' map thread renders a region (it takes the same lock for every pixel). The other tiles of a region now reuse the objects the first lookup returned. Exact variant: if FTB Chunks' map thread asks for a region to be re-rendered while the rebuild is running, that render starts with the next rebuild, one frame later, instead of during this one. That timing is not new: without the switch a change from the map thread is picked up in this rebuild or the next, depending on thread timing, so one rebuild later is a timing FTB Chunks produces too.

**Idea:** Collections Of Optimizations (ftbchunks.memoMinimapRegions), idea text only

With Collections Of Optimizations: COO's ftbchunks.memoMinimapRegions makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** one minimap rebuild while FTB Chunks' map thread holds its lock (rendering a region) 290.4 -> 223.2 us (1.3x); without that contention 216.9 -> 218.7 us (0.99); Ryzen 9 3900X with an RTX 3080, median of 7 alternating JVM rounds

---

### ftbchunks_hidden_minimap_upload_defer

**Since:** 1.0.49 · **Target:** FTB Chunks 2001.3.8 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`MinimapHiddenDeferMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ftbchunks_minimap_c49/MinimapHiddenDeferMixin.java), [`MinimapHiddenReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ftbchunks_minimap_c49/MinimapHiddenReleaseMixin.java)

**FTB Chunks' hidden minimap is updated only when it can be seen.** FTB Chunks rebuilds its minimap texture before it checks whether the minimap is shown, and it hides its own minimap by default when Xaero's Minimap, JourneyMap or VoxelMap is installed, so a hidden minimap still uploads its texture. While the minimap is hidden the uploads are now kept back and sent the moment anything can see the texture (the minimap showing again, FTB Chunks' claim screen, another mod reading it), so what is shown is what FTB Chunks uploaded. Exact variant: map pixels FTB Chunks re-rendered after the last rebuild can show up to one rebuild earlier when another reader asks for the texture; both are the same again at the next rebuild. That timing is not new: without the switch a change from the map thread reaches the texture in this rebuild or the next, depending on thread timing, so a reader seeing it one rebuild early is a timing FTB Chunks produces too.

**Idea:** Collections Of Optimizations (ftbchunks.skipHiddenMinimapWork), idea text only

With Collections Of Optimizations: COO's ftbchunks.skipHiddenMinimapWork makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** one minimap rebuild while the minimap is hidden 220.3 -> 9.1 us (24x; 7.2 us with the other two switches); while shown 220.5 -> 226.1 us alone (0.98) and 217.3 -> 30.6 us with the other two switches; Ryzen 9 3900X with an RTX 3080, median of 7 alternating JVM rounds
