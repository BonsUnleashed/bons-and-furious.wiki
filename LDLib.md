# LDLib

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **LDLib 1.0.52.a** (mod id `ldlib`), client-side: a texture without LDLib metadata gets LDLib's own "no metadata" answer directly, instead of an exception with a full stack trace at every resource reload. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`ldlib_metadata_no_throw`](#ldlib_metadata_no_throw) | LDLib 1.0.52.a | CLIENT | 1.0.45 | opt |

---

### ldlib_metadata_no_throw

**Since:** 1.0.45 · **Target:** LDLib 1.0.52.a · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LDLMetadataSectionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ldlib_metadata/LDLMetadataSectionMixin.java)

**LDLib texture metadata without exceptions.** At each resource reload LDLib asks every block and item texture for its LDLib metadata section; nearly none has one, and each miss throws and discards an exception with a full stack trace (about 50,000 per reload in a pack this size). A missing section now gives LDLib's "no metadata" answer directly, the value it ends up with anyway; read and parse errors still reach LDLib's own catch block.

**Idea:** Collections Of Optimizations (ldlib.skipMissingMetadataThrow), idea text only

With Collections Of Optimizations (tested 5.1, client): its option ldlib.skipMissingMetadataThrow changes the same lookup. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 705 -> 90 ns per texture lookup (80 extra stack frames: 2,067 -> 100 ns); 20,000 lookups in 10 metadata situations identical (Core Ultra 9 285K, JDK 25)
