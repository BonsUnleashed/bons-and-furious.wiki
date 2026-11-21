# Smart Particles

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Smart Particles 20.1.10** (mod id `smart_particles`), a client-side fix: its reused particle array is emptied when the game switches levels, so old particles no longer keep the previous world in memory. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`smartparticles_heap_slot_clear`](#smartparticles_heap_slot_clear) | Smart Particles 20.1.10 | CLIENT | 1.0.46 | fix |

---

### smartparticles_heap_slot_clear

**Since:** 1.0.46 · **Target:** Smart Particles 20.1.10 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`ParticleEngineHeapClearMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/smartparticles_heap/ParticleEngineHeapClearMixin.java)

**Empty Smart Particles' particle heap on a level change.** Smart Particles enforces its particle limit with a reusable array of up to 5000 particles. It only ever reads the slots it fills in the same tick, but it never empties the others, so after a quieter tick or a dimension change old particles stayed in the array, and each particle keeps its world (with its player, chunks and entities) in memory. When the game switches levels (dimension change, world join, logout) the array's slots and Smart Particles' keep set are now emptied; the array itself stays, and nothing Smart Particles reads changes.

**Idea:** ours

**Measured:** offline on Minecraft's particle engine with Smart Particles' own mixin (Core Ultra 9 285K): 6 level changes and a logout left 2 of 7 old worlds in memory as shipped, 0 with the switch; 240 ticks with 16,904 particles, level changes and limit / culling changes kept and removed exactly the same particles as shipped.
