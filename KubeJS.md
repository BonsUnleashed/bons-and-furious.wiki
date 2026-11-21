# KubeJS

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **KubeJS 2001.6.5-build.26** (mod id `kubejs`): on every resource and data reload, KubeJS's generated pack finds the files of each listed folder from a sorted index instead of testing every file it holds against the folder's name, and hands them over in the same order. The second is a trade-off that ships switched off: it skips KubeJS's extra scan for badly named files and its per-file readability test at start-up and on every reload, so KubeJS no longer warns about file names with capital letters or invalid characters, and a file that cannot be read is loaded as an empty file (KubeJS prints an error for it) instead of being left out. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`kubejs_generated_pack_index`](#kubejs_generated_pack_index) | KubeJS 2001.6.5-build.26 | BOTH | 1.0.49 | opt |
| [`kubejs_skip_file_probes`](#kubejs_skip_file_probes) | KubeJS 2001.6.5-build.26 | BOTH | 1.0.49 | change |

---

### kubejs_generated_pack_index

**Since:** 1.0.49 · **Target:** KubeJS 2001.6.5-build.26 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GeneratedPackIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/kubejs_c49/GeneratedPackIndexMixin.java)

**KubeJS's generated pack lists folders from a sorted index.** Every time a resource or data reload lists a folder, KubeJS's generated pack tests every file it holds (everything in kubejs/data or kubejs/assets plus what scripts generate) against the folder's name; with thousands of files and a few hundred listed folders per reload that is millions of name tests on both sides. Each generated file set now gets a sorted index once; a listing finds its matches directly and hands them over in exactly the order KubeJS did, so every reload sees the same files in the same order.

**Idea:** Collections Of Optimizations (vanilla.kubejsIndexedGeneratedPack), idea text only

With Collections Of Optimizations: COO's vanilla.kubejsIndexedGeneratedPack makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** with 3,000 generated files one folder listing 21.3 -> 0.59 us; a whole reload (the generated set, the index and 1,531 listings) 32.8 -> 3.6 ms; Ryzen 9 3900X, median of 9 alternating JVM rounds

---

### kubejs_skip_file_probes

**Since:** 1.0.49 · **Target:** KubeJS 2001.6.5-build.26 · **Side:** BOTH · **Kind:** change

**Mixin:** [`GeneratedPackProbesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/kubejs_c49/GeneratedPackProbesMixin.java)

**KubeJS skips its file-name scan and per-file readability test.** At start-up and on every reload KubeJS walks its kubejs/assets and kubejs/data folders an extra time to warn about badly named files, and opens every file there once more to test that it can be read; with thousands of files and an antivirus scanner that can take seconds. With the switch on both are skipped.

**Trade-off** (off by default): KubeJS no longer warns about file names with capital letters or invalid characters, and a file that cannot be read is loaded as an empty file (KubeJS prints an error for it) instead of being left out; readable files load exactly as before.

**Idea:** Collections Of Optimizations (vanilla.kubejsSkipFileNameScan), idea text only

With Collections Of Optimizations: COO's vanilla.kubejsSkipFileNameScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** with 3,000 files the name scan 256 ms -> 0 and the generated-set build 481 -> 390 ms per reload; Ryzen 9 3900X, median of 9 alternating JVM rounds

**Ships switched off.** Set the key to `true` to use it.
