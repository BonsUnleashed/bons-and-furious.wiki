# EndingLibrary

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **EndingLibrary 2.2.2 (and EndingLibraryTweaked 2.2.1fix)** (mod id `ending_library`): about thirty parts of EndingLibrary (camera, key mappings, screens, renderers, player and server ticks) ask for an entity's EndingLibrary data many times per frame and tick, and each ask first builds a backup answer that is then thrown away. The switch skips that backup whenever the answer EndingLibrary already holds is there, which is always the case once its data is registered, so the result is the same. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`endinglibrary_cap_fallback_lazy`](#endinglibrary_cap_fallback_lazy) | EndingLibrary 2.2.2 (and EndingLibraryTweaked 2.2.1fix) | BOTH | 1.0.49 | opt |

---

### endinglibrary_cap_fallback_lazy

**Since:** 1.0.49 · **Target:** EndingLibrary 2.2.2 (and EndingLibraryTweaked 2.2.1fix) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CommonProxyCapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/endinglibrary_coo49/CommonProxyCapMixin.java)

**EndingLibrary's capability getters skip a lookup whose answer they never use.** About thirty parts of EndingLibrary (camera, key mappings, screens, renderers, player and server ticks) ask for an entity's EndingLibrary data many times per frame and tick. Each ask first builds a backup answer (a new text from the data's name and a table lookup with it) and then uses the answer EndingLibrary already holds, so the backup is thrown away. The switch skips building the backup when the held answer is there, which is always the case once EndingLibrary has registered its data; the result is the same.

**Idea:** Collections Of Optimizations (endinglibrary.leanCameraCapLookup), idea text only

With Collections Of Optimizations: COO's endinglibrary.leanCameraCapLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on both EndingLibrary builds, 4,000 random registration states x 5 calls each: identical answers and errors; against the unmodified CommonProxy (as EndingLibrary ships it, in its own class loader) per call of the four optional getters 41.5-44.9 -> 13.3-13.7 ns, 48-56 -> 0 bytes (Ryzen 9 3900X).
