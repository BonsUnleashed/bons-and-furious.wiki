# Block Swap

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Block Swap 5.0.0.0** (mod id `blockswap`), server-side: with its `retro_gen` option on, Block Swap first checks which block states each 16-block section of an old chunk holds, skips the sections with nothing to swap and looks closely only where a swap target sits, instead of looking up all 98,304 positions of the chunk one by one. The same blocks are swapped in the same order; nothing changes while `retro_gen` is off. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`blockswap_retrogen_palette_scan`](#blockswap_retrogen_palette_scan) | Block Swap 5.0.0.0 | SERVER | 1.0.49 | opt |

---

### blockswap_retrogen_palette_scan

**Since:** 1.0.49 · **Target:** Block Swap 5.0.0.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`RetroGenScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/blockswap_c49/RetroGenScanMixin.java)

**Block Swap's retro-gen skips sections with nothing to swap.** With retro_gen on, Block Swap looks at every one of the 98,304 positions of every old chunk once, one world lookup each, to find blocks it should swap. It now first checks which block states each 16-block section actually holds: a section without anything Block Swap swaps is skipped, and in the others it looks closely only where a swap target sits. The same blocks are swapped in the same order, with the same results. Nothing changes while retro_gen is off.

**Idea:** Collections Of Optimizations (blockswap.paletteFilteredRetroGen, blockswap.scanPaletteIds), idea text only

With Collections Of Optimizations: COO's MixinSwapper makes the same change; whenever COO's own mixin plugin applies it this switch steps aside, otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Block Swap 5.0.0.0 (Ryzen 9 3900X): 3,000 random old chunks (single-block, mixed and nearly empty sections, swaps whose new block writes a neighbour, a debug world, a chunk the level does not hold): the same 46,874,298 block writes in the same order with the switch on and off; a full chunk without anything to swap 1.54 -> 0.46 ms, with six swap targets 1.68 -> 0.81 ms.
