# Xaero's World Map

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls for **Xaero's World Map 1.47.0** (mod id `xaeroworldmap`), all client-side: new map tiles share one empty height table until they get a height, instead of each making two 8 KiB tables that are mostly thrown away at once, and a tile's upload buffer is refilled without waiting for its last upload on the graphics card. Four are trade-offs that ship switched off: less upload time per frame at high frame rates and an upload pass at most every few milliseconds outside the map screen (new tiles appear a little more slowly while you play), first tile uploads timed by the graphics card instead of by waiting for it (World Map may then upload more tiles per frame), and the free video memory asked for at most once per interval (unloading regions when video memory runs low can start a little later). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`xaeroworldmap_lazy_tile_heights`](#xaeroworldmap_lazy_tile_heights) | Xaero's World Map 1.47.0 | CLIENT | 1.0.49 | opt |
| [`xaeroworldmap_unpack_pbo_orphan`](#xaeroworldmap_unpack_pbo_orphan) | Xaero's World Map 1.47.0 | CLIENT | 1.0.49 | opt |
| [`xaeroworldmap_upload_benchmark_async`](#xaeroworldmap_upload_benchmark_async) | Xaero's World Map 1.47.0 | CLIENT | 1.0.49 | change |
| [`xaeroworldmap_upload_headroom`](#xaeroworldmap_upload_headroom) | Xaero's World Map 1.47.0 | CLIENT | 1.0.49 | change |
| [`xaeroworldmap_upload_pass_interval`](#xaeroworldmap_upload_pass_interval) | Xaero's World Map 1.47.0 | CLIENT | 1.0.49 | change |
| [`xaeroworldmap_vram_poll_interval`](#xaeroworldmap_vram_poll_interval) | Xaero's World Map 1.47.0 | CLIENT | 1.0.49 | change |

---

### xaeroworldmap_lazy_tile_heights

**Since:** 1.0.49 · **Target:** Xaero's World Map 1.47.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`WmLazyHeightsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaeroworldmap_c49/WmLazyHeightsMixin.java)

**Xaero's World Map: map tiles share one empty height table until they get a height.** World Map makes a texture with two 8 KiB height tables for every map tile position near you and throws most of them away at once when nothing was drawn there, which makes a lot of short-lived garbage at high render distances. With this switch new tiles share one empty table and get their own the first time a height is written or loaded; removing a height from the empty table leaves it empty. Every height a tile reports, and every byte of the map cache, is the same.

**Idea:** Collections Of Optimizations (xaeroworldmap.lazyTileHeights), idea text only

With Collections Of Optimizations: COO's xaeroworldmap.lazyTileHeights makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a new map tile texture 1,507 -> 38 ns and 15,798 -> 104 bytes; heights written into a tile that has its own tables 3.28 -> 3.40 ns, no bytes either way (two runs without the switch differ by up to 6 %); 3,000 random tiles (57,963 height changes and cache reads, 4,074 errors) gave the same heights, errors and cache bytes (Core Ultra 9 285K)

---

### xaeroworldmap_upload_headroom

**Since:** 1.0.49 · **Target:** Xaero's World Map 1.47.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`WmUploadHeadroomMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaeroworldmap_c49/WmUploadHeadroomMixin.java)

**Xaero's World Map: less upload time per frame at high frame rates.** World Map uploads new map tiles to the graphics card for up to a quarter of max(3 ms, the time left in the frame) on every frame, so at high frame rates the 3 ms floor applies and uploading can take 0.75 ms of every frame. With this switch the floor is the value instead while the world map screen is not open (1000 = 0.25 ms per frame).

**Trade-off** (off by default): at high frame rates new map tiles appear more slowly while you play; the world map screen is unchanged.

**Value:** upload time floor in microseconds, default 1000 (COO's default), range 100-3000

**Idea:** Collections Of Optimizations (xaeroworldmap.uploadHeadroomMicros), idea text only

With Collections Of Optimizations: COO's xaeroworldmap.uploadHeadroomMicros makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline the handler sits on the upload pass's 3 ms constant and hands back the value outside the map screen; the frame time it saves is measured in the game only

**Ships switched off.** Set the key to `true` to use it.

---

### xaeroworldmap_upload_pass_interval

**Since:** 1.0.49 · **Target:** Xaero's World Map 1.47.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`WmUploadPassMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaeroworldmap_c49/WmUploadPassMixin.java)

**Xaero's World Map: the map upload pass runs at most every few milliseconds outside the map screen.** World Map runs its upload pass on every frame: it flushes the game's draw buffers, checks for graphics errors, walks every map region in processing and uploads what is ready. With this switch the pass is left out on frames that come less than the value after the last pass, while the world map screen is not open; everything else World Map does per frame runs as before.

**Trade-off** (off by default): at frame rates above 1000 / value per second new map tiles appear up to the value later and the map fills a little more slowly; the world map screen is unchanged.

**Value:** milliseconds between upload passes, default 4 (COO's default), range 1-1000

**Idea:** Collections Of Optimizations (xaeroworldmap.renderProcessInterval), idea text only

With Collections Of Optimizations: COO's xaeroworldmap.renderProcessInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline at 5,000 frames per second (0.2 ms frames) with the value 4: 48 upload passes ran in 200 ms and 909 were left out, never two closer than 4.00 ms; World Map's own pause passes through; the frame time it saves is measured in the game only

**Ships switched off.** Set the key to `true` to use it.

---

### xaeroworldmap_unpack_pbo_orphan

**Since:** 1.0.49 · **Target:** Xaero's World Map 1.47.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`WmUnpackPboMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaeroworldmap_gpu_c49/WmUnpackPboMixin.java)

**Xaero's World Map: a map tile's upload buffer is refilled without waiting for its last upload.** Before each tile upload World Map maps the tile's 16 KiB pixel buffer for writing; when the buffer's last upload is still queued on the graphics card, the driver can make the game wait for it, and every map also asks the driver for the buffer's size. With this switch a tile whose pixels fill the whole buffer maps it with the flag that tells the driver the old contents are not needed, so it can hand out fresh memory instead of waiting, and the size question is left out. Exact variant: every byte an upload reads is written first, so every map tile gets the same pixels; only how the driver provides the buffer's memory can differ. Compressed tiles and drivers without this kind of map run as before.

**Idea:** Collections Of Optimizations (xaeroworldmap.orphanUploadPbo), idea text only

With Collections Of Optimizations: COO's xaeroworldmap.orphanUploadPbo makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** on World Map's own tile write with the tile's last upload still queued behind a frame's rendering (4 ms on the graphics card): 3,975 -> 67 us per write (99th percentile 5,758 -> 300 us); compressed tiles 4,095 -> 3,995 us (unchanged, two runs without the switch differ by 2 %); 400 tile writes, each uploaded and read back, gave the same pixels (RTX 4090, NVIDIA 621.01)

---

### xaeroworldmap_upload_benchmark_async

**Since:** 1.0.49 · **Target:** Xaero's World Map 1.47.0 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`WmUploadTimerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaeroworldmap_gpu_c49/WmUploadTimerMixin.java), [`WmUploadFinishMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaeroworldmap_gpu_c49/WmUploadFinishMixin.java)

**Xaero's World Map: its first tile uploads are timed by the graphics card instead of by waiting for it.** For the first 256 to 512 tile uploads of each kind after the game starts World Map times each one by making the game wait until the graphics card has finished everything queued so far (glFinish), the frame's own drawing included, and uses the averages for the rest of the session to decide how many tiles to upload per frame. With this switch the graphics card writes a timestamp before and after each timed upload and World Map reads the result a frame or two later, without waiting; the averages are made from the same number of uploads. Without timer queries the timing runs as before.

**Trade-off** (off by default): the averages are the graphics card's own time for the uploads, which is shorter than the waited time, so World Map can upload more tiles per frame than without the switch (still at most its own limits).

**Idea:** Collections Of Optimizations (xaeroworldmap.skipUploadBenchmark), idea text only

With Collections Of Optimizations: COO's xaeroworldmap.skipUploadBenchmark makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** while World Map times its uploads, 12 tile uploads behind a frame's rendering (4 ms on the graphics card) took 4,983 -> 634 us per frame; afterwards 196 -> 211 us (rounds 0.75 to 1.14 of each other); the time per upload it keeps 374 us -> 8.5 us (its limit is 1 ms); the same pixels uploaded and the same 32 samples (RTX 4090, NVIDIA 621.01)

**Ships switched off.** Set the key to `true` to use it.

---

### xaeroworldmap_vram_poll_interval

**Since:** 1.0.49 · **Target:** Xaero's World Map 1.47.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`WmVramPollMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaeroworldmap_gpu_c49/WmVramPollMixin.java)

**Xaero's World Map: the free video memory question to the driver is asked at most once per interval.** On NVIDIA and AMD drivers World Map asks the driver for the free video memory at the end of every frame, a question the driver answers only after it has caught up with the commands queued before it. World Map uses the answer to unload map regions when less than 200 MB is free, and shows it in its debug line. With this switch it asks at most once per interval and keeps the last answer in between.

**Trade-off** (off by default): region unloading when video memory runs low can start up to the interval later, and the debug line updates once per interval.

**Value:** milliseconds between two questions, default 500 (COO's default), range 1-60000

**Idea:** Collections Of Optimizations (xaeroworldmap.vramPollInterval), idea text only

With Collections Of Optimizations: COO's xaeroworldmap.vramPollInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** right after a frame's rendering was queued (4 ms on the graphics card) the question took 44.0 us per frame, 1.8 us with the switch (1.1 -> 0.1 us with the graphics card idle); over 3 s of 1 ms frames 6 questions instead of 3,000, never two within 500 ms, the last answer kept in between (RTX 4090, NVIDIA 621.01)

**Ships switched off.** Set the key to `true` to use it.
