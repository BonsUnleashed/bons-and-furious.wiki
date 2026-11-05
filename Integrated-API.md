# Integrated API

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Integrated API 1.8.2** (mod id `integrated_api`): its own terrain blending around its structures adds, for every block of a chunk near structures, a term for every one of its structure pieces and jigsaw junctions nearby, although a term is exactly zero outside its reach. Now each chunk's pieces are looked at once and each block adds only the terms that reach it, in the same order, so the terrain comes out the same to the last bit. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`integratedapi_beardifier_influence_bounds`](#integratedapi_beardifier_influence_bounds) | Integrated API 1.8.2 | BOTH | 1.0.49 | opt |

---

### integratedapi_beardifier_influence_bounds

**Since:** 1.0.49 · **Target:** Integrated API 1.8.2 · **Side:** BOTH (world generation) · **Kind:** opt

**Mixin:** [`IapiBoundsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/integratedapi_c49/IapiBoundsMixin.java)

**Integrated API terrain blending only looks at the pieces that reach each block.** Integrated API adds its own terrain blending around its structures: for every block of a chunk near structures (196,608 in a 768-high chunk) it adds up a term for every one of its structure pieces and jigsaw junctions nearby, although a term is exactly zero outside its blending kernel, and in chunks near other mods' structures its lists are empty. Now each chunk's pieces are looked at once, and for each block Integrated API adds only the terms whose kernel reaches it, in the same order, with its own code; where none reaches, the value is passed on unchanged. Every term left out is exactly zero, so the result is the same to the last bit. It only acts where the Beardifier check of worldgen_empty_beardifier_marker trusts every mod's code in this class.

**Idea:** Collections Of Optimizations (integratedapi.skipEmptyBeardifier), idea text only

**Measured:** offline on Integrated API 1.8.2 with the pack's Beardifier mixins (Ryzen 9 3900X): 300 random structure sets (all four adaptation kinds, custom kernels, up and down), 7.7 million positions bit-identical, and the helper alone with -0.0, NaN and infinities handed in; per block 24 pieces + 80 junctions 783 -> 38 ns, 6 + 12 197 -> 32 ns, no Integrated API terms 83 -> 80 ns, a single nearby piece 19.1 -> 19.9 ns.
