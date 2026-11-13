# Just Dire Things

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Just Dire Things 1.1.11** (mod id `justdirethings`), both client-side: the per-frame search for machines with their area preview switched on walks each nearby chunk's own list of block entities instead of copying it first, and draws the same previews. The second is a trade-off that ships switched off: a chunk that held no machine with its preview on is looked at again only once a second, so a preview switched on, or a newly placed machine with its preview on, can take up to a second to appear. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`justdirethings_area_preview_chunk_memo`](#justdirethings_area_preview_chunk_memo) | Just Dire Things 1.1.11 | CLIENT | 1.0.49 | change |
| [`justdirethings_area_preview_no_copy`](#justdirethings_area_preview_no_copy) | Just Dire Things 1.1.11 | CLIENT | 1.0.49 | opt |

---

### justdirethings_area_preview_no_copy

**Since:** 1.0.49 · **Target:** Just Dire Things 1.1.11 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`AreaPreviewNoCopyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/justdirethings_coo49/AreaPreviewNoCopyMixin.java)

**Just Dire Things: the area preview walks block entities without copying them.** On every frame Just Dire Things looks through the block entities of the 13 by 13 chunks around the player for machines whose area preview is switched on, and first copies each chunk's block entities into a new list. The switch walks the chunk's own list instead. Nothing in that walk adds or removes a block entity, and the list only changes on the render thread that runs the walk, so the same block entities are visited in the same order and the same previews are drawn.

**Idea:** Collections Of Optimizations (justdirethings.leanAreaPreviewScan), idea text only

With Collections Of Optimizations: COO's justdirethings.leanAreaPreviewScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Just Dire Things 1.1.11 (Ryzen 9 3900X; 1.1.3 to 1.1.10 have the same code): 180 frames of random worlds drew the same previews, vertex for vertex. One frame with 1,095 block entities around and one shown preview 27.2 -> 22.7 microseconds and 33.9 -> 22.1 KB.

---

### justdirethings_area_preview_chunk_memo

**Since:** 1.0.49 · **Target:** Just Dire Things 1.1.11 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`AreaPreviewChunkMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/justdirethings_coo49/AreaPreviewChunkMemoMixin.java)

**Just Dire Things: chunks without a shown area preview are looked at once a second.** Even without copying, the area preview walks every block entity of the 13 by 13 chunks around the player on every frame. With the switch on, a chunk that held no machine with its area preview switched on is not walked again until a second has passed; chunks that show a preview are walked on every frame as before.

**Trade-off** (off by default): an area preview switched on, or a newly placed machine with its preview on, can take up to one second to appear. Switching a preview off still shows at once.

**Idea:** Collections Of Optimizations (justdirethings.leanAreaPreviewScan), idea text only

With Collections Of Optimizations: COO's justdirethings.leanAreaPreviewScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Just Dire Things 1.1.11 (Ryzen 9 3900X): 720 frames with previews switched on and off between them drew exactly what the game draws without the switch, minus exactly the previews the one-second rule hides. One frame with 1,095 block entities around and one shown preview 27.2 -> 13.7 microseconds together with the copy-free walk.

**Ships switched off.** Set the key to `true` to use it.
