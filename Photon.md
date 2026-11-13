# Photon

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Photon 1.1.17** (mod id `photon`), all client-side: Photon's map of block effects drops the empty entries that ended effects leave behind, where it used to grow by about 140 bytes for every such block position until you changed dimension. On the render thread, billboard particles and trail ribbons reuse the vectors they used to build anew on every frame, and particles without a light module reuse their light position while they stay in one block; Photon draws the same vertices with the same light. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`photon_block_effect_cache_prune`](#photon_block_effect_cache_prune) | Photon 1.1.17 | CLIENT | 1.0.49 | fix |
| [`photon_particle_light_pos_reuse`](#photon_particle_light_pos_reuse) | Photon 1.1.17 | CLIENT | 1.0.49 | opt |
| [`photon_particle_quad_scratch`](#photon_particle_quad_scratch) | Photon 1.1.17 | CLIENT | 1.0.49 | opt |
| [`photon_trail_ribbon_scratch`](#photon_trail_ribbon_scratch) | Photon 1.1.17 | CLIENT | 1.0.49 | opt |

---

### photon_block_effect_cache_prune

**Since:** 1.0.49 · **Target:** Photon 1.1.17 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`BlockEffectCachePruneMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/photon_c49/BlockEffectCachePruneMixin.java)

**Photon block effects no longer leave empty cache entries behind.** Photon keeps a list of block effects for every block position that ever showed one. When an effect ends because its block changed or unloaded, Photon empties the position's list but keeps the entry, so the map grows by about 140 bytes for every position whose effect ended until you change dimension. Fix: when an effect starts at a new position and the map has reached twice the entries it kept at its last cleanup (at least 64), the empty entries are removed; Photon treats a missing entry exactly like an empty one, so every effect starts, stops and is removed as before, and effects that end or start again at a known position cost nothing extra.

**Idea:** Collections Of Optimizations (photon.dropEmptyEffectCacheEntries), idea text only

With Collections Of Optimizations: COO's photon.dropEmptyEffectCacheEntries makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** after 20,000 effects ended at new positions the stock map holds 20,000 empty entries (142.5 bytes each), with the fix 29; starting effects at new positions 89.7 -> 79.9 ns per effect (a smaller map); an effect that ends and starts again at a known position 36.3 -> 37.9 ns (speed ratio 0.998; stock against stock 1.004); Ryzen 9 3900X, medians of 15 (new positions) and 25 (known position) alternating JVM rounds

---

### photon_particle_light_pos_reuse

**Since:** 1.0.49 · **Target:** Photon 1.1.17 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`TileParticleLightPosMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/photon_c49/TileParticleLightPosMixin.java)

**Photon particles reuse their light position while they stay in one block.** Every tick, every Photon particle without a light module builds a new block position from where it is and asks its emitter for the light there. Each particle now keeps the position it built last and hands it over again while it stays in the same block; the light is still looked up every tick. Exact variant: the emitter may get the same (unchangeable) position object on consecutive ticks; its value and the light are the ones Photon computes.

**Idea:** Collections Of Optimizations (photon.leanParticleLight), idea text only

With Collections Of Optimizations: COO's photon.leanParticleLight makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a particle that stays in its block 21.98 -> 15.65 ns and 40 -> 16 B per light lookup; one that changes block on every tick 76.94 -> 78.62 ns (speed ratio 0.994; stock against stock 1.012); Ryzen 9 3900X, median of 15 alternating JVM rounds

---

### photon_particle_quad_scratch

**Since:** 1.0.49 · **Target:** Photon 1.1.17 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`TileParticleQuadScratchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/photon_c49/TileParticleQuadScratchMixin.java)

**Photon billboard particles reuse their four corner vectors.** Photon builds four new corner vectors for every billboard-style particle on every frame; the JIT removes the method's other temporary objects but not these. On the render thread the four corners now come from four reused vectors set to the same values, and Photon's own code turns them into the same four vertices. Photon's parallel particle rendering (other threads) is unchanged.

**Idea:** Collections Of Optimizations (photon.leanParticleQuads), idea text only

With Collections Of Optimizations: COO's photon.leanParticleQuads makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 92.1 -> 86.3 ns and 128 -> 32 B per billboard particle and frame (rotated particles 159.1 -> 158.7 ns); Ryzen 9 3900X, median of 15 (rotated: 9) alternating JVM rounds

---

### photon_trail_ribbon_scratch

**Since:** 1.0.49 · **Target:** Photon 1.1.17 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`TrailTailArrayScratchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/photon_c49/TrailTailArrayScratchMixin.java)

**Photon trail ribbons reuse the vectors they carry from segment to segment.** For every segment of every trail on every frame Photon builds about ten vectors; the JIT removes all but two, the segment's normal and its upper edge, which are carried on to the next segment. On the render thread those two now come from reused vectors (two of each, taken in turn, so the previous segment's stay untouched), and Photon's own code draws the same ribbon. Photon's parallel trail rendering (other threads) is unchanged.

**Idea:** Collections Of Optimizations (photon.leanTrailVertices), idea text only

With Collections Of Optimizations: COO's photon.leanTrailVertices makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a 32-segment trail 1,714 -> 1,749 ns (speed ratio 0.987; stock against stock 1.001) and 1,616 -> 80 B per frame, an 8-segment trail 581.5 -> 530.7 ns and 408 -> 0 B; Ryzen 9 3900X, median of 15 (8 segments: 9) alternating JVM rounds
