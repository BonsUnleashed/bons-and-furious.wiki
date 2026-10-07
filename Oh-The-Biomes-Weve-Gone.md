# Oh The Biomes We've Gone

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 170-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Oh The Biomes We've Gone 1.8.0** (mod id `biomeswevegone`), a world-generation control: its terrain passes are skipped in chunks where its biomes cannot be. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`biomeswevegone_foreign_chunk_skip`](#biomeswevegone_foreign_chunk_skip) | Oh The Biomes We've Gone 1.8.0 | SERVER | 1.0.28 | opt |

---

### biomeswevegone_foreign_chunk_skip

**Since:** 1.0.28 · **Target:** Oh The Biomes We've Gone 1.8.0 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`SurfaceRegionCaptureMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/SurfaceRegionCaptureMixin.java), [`SurfaceRegionReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/SurfaceRegionReleaseMixin.java), [`CragGardenSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/CragGardenSkipMixin.java), [`BasaltBarreraSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/BasaltBarreraSkipMixin.java)

**BWG terrain passes skipped where their biome cannot be.** After every chunk's surface step, in every dimension, BWG runs its Crag Gardens and Basalt Barrera terrain passes: each builds noise objects and then looks up the biome of every column, changing only columns in its own biome. That lookup can only reach the noise biomes of this chunk and its eight neighbours. When all nine are present and past the biome step and none of their biome palettes can hold the pass's biome, no column can match and the pass is skipped. In every other case, and in any chunk where the biome could appear, the pass runs as before.

**Measured:** the check costs 3.3 us per pass on real classes, against 70-120 us for a pass that finds nothing; 15,760 checks identical.
