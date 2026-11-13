# Create: Copycats+

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Create: Copycats+ 3.0.10 (3.0.8 identical)** (mod id `copycats`): block states remember whether they are Create's copycat base, so the light and face-hiding checks that light updates and chunk meshing make for nearly every block skip a registry lookup and a text comparison. Its migration checks return at once for block entities and structure template blocks that are not copycats, and nothing that loads or generates comes out differently. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`copycats_migration_fast_path`](#copycats_migration_fast_path) | Copycats+ 3.0.10 (3.0.8 identical) | BOTH | 1.0.49 | opt |
| [`copycats_occlusion_holder_memo`](#copycats_occlusion_holder_memo) | Copycats+ 3.0.10 (3.0.8 identical) | BOTH | 1.0.49 | opt |

---

### copycats_migration_fast_path

**Since:** 1.0.49 · **Target:** Copycats+ 3.0.10 (3.0.8 identical) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MigrationManagerFastMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/copycats_migration_c49/MigrationManagerFastMixin.java)

**Copycats+ migration checks skip what cannot need migrating.** Copycats+ checks every block entity a chunk sets (chunk loads, placements) for an old Create copycat that needs migrating: a config read, a block read, a registry lookup and a string compare, and it reads the same config for every structure template block. Block entities whose type is not Create's copycat type, and template blocks that are not Copycats+ copycat blocks, are now returned at once; they are exactly the ones Copycats+ returns unchanged after its checks, so nothing that loads or generates comes out differently.

**Idea:** Collections Of Optimizations (copycats.fastMigrationChecks), idea text only

With Collections Of Optimizations: COO's copycats.fastMigrationChecks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a block entity that is not a copycat 26.1 -> 4.6 ns and 39 -> 0 B per check; a template block that is not a copycat 4.9 -> 4.5 ns; Ryzen 9 3900X, median of 7 alternating JVM rounds

---

### copycats_occlusion_holder_memo

**Since:** 1.0.49 · **Target:** Copycats+ 3.0.10 (3.0.8 identical) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CopycatOcclusionMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/copycats_c49/CopycatOcclusionMemoMixin.java)

**Copycats+: block states remember whether they are a copycat base.** Each time the game asks whether a block state blocks light and hides neighbouring faces (light updates and chunk meshing ask it for nearly every block), Copycats+ first checks whether the state's block is Create's copycat base: a registry lookup and a text comparison on every call. The switch keeps that answer in the block state (one byte) after the first successful check, since a block's registry entry never changes once it is bound, and the same answer comes back; a block that is not bound yet is asked again every time, as before.

**Idea:** Collections Of Optimizations (copycats.memoStateOcclusion), idea text only

With Collections Of Optimizations: COO's copycats.memoStateOcclusion makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): all 24,135 vanilla block states and test blocks (an unbound block, a copycat base, other blocks, a Create bracket) give the same answer with the switch off, on and on again (24,157 checks, 0 failures); one check 11.28 -> 8.87 ns (7 child-JVM rounds each, alternating, median).
