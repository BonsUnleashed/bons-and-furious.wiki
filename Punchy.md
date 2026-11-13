# Punchy

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Punchy 2.8g** (mod id `punchy`), client-side: its geo and model scans, whose tables nothing in Punchy 2.8g reads, wait until something reads them, and its debug trace around every entity render, which nothing reads either, returns at once. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`punchy_emf_trace_skip`](#punchy_emf_trace_skip) | Punchy 2.8g | CLIENT | 1.0.45 | opt |
| [`punchy_lazy_resource_scans`](#punchy_lazy_resource_scans) | Punchy 2.8g | CLIENT | 1.0.45 | opt |

---

### punchy_lazy_resource_scans

**Since:** 1.0.45 · **Target:** Punchy 2.8g · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeoRegistryLazyScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/punchy/GeoRegistryLazyScanMixin.java)

**Punchy geo and model scans wait for a reader.** On every resource reload Punchy lists and parses every geo file and every block and item model file of every resource pack into two tables, on the game thread, and nothing in Punchy 2.8g ever reads those tables. Now the two scans wait until something reads them: the first reader runs Punchy's own load once more with the same packs, which rebuilds the tables exactly as the reload would have, and a new reload drops a wait that never ran. It only waits when no class in Punchy's own jar reads the tables (checked once per session), so in Punchy 2.8g the scans simply never run.

**Idea:** Collections Of Optimizations (punchy.skipUnusedGeoScan), idea text only; waiting instead of skipping: ours

With Collections Of Optimizations (tested 5.1, client): its option punchy.skipUnusedGeoScan changes the same model scans. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Punchy's own classes (Core Ultra 9 285K), all five tables and 230 reader answers identical after the first read; a reload over 15 packs (12,082 model files) took 195 -> 9 ms (a pack with ~100,000 model files: ~1.5 s).

---

### punchy_emf_trace_skip

**Since:** 1.0.45 · **Target:** Punchy 2.8g · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EmfDebugTraceSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/punchy/EmfDebugTraceSkipMixin.java)

**Punchy debug trace skipped.** Punchy wraps every living-entity render in a debug trace: with Entity Model Features present it builds a record per mob per frame (registry name, display name, class names, a model part-name map), and even without it every render creates a new list. Nothing reads the trace (its log line is empty and its record methods are never called). Now the trace returns at once. Only Punchy's private debug state differs; every render, value and call stays the same, and a Punchy build whose trace does something makes the switch step aside.

**Idea:** Collections Of Optimizations (punchy.skipEmfDebugTrace), idea text only

With Collections Of Optimizations (tested 5.1, client): its option punchy.skipEmfDebugTrace skips the same trace. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Punchy's own classes (Core Ultra 9 285K), push+pop per entity render 108.9 -> 5.1 ns and 458 -> 24 bytes with EMF compat on, 26.4 -> 1.4 ns and 144 -> 0 bytes without; no exception, entities and trace state untouched.
