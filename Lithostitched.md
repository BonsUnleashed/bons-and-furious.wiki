# Lithostitched

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Lithostitched 1.4.11** (mod id `lithostitched`), all on the side that generates the world. Two work while a structure is assembled: the template pool shuffle for every jigsaw connector runs on plain arrays instead of streams, with the same random draws in the same order, and each block swap processor turns its id map into a block-to-block table once instead of looking every block of a structure piece up in the registry and its id map. The third, added in 1.1.4, looks at the biomes of a column before a jigsaw structure measures its ground, so a try whose structure is allowed in none of them ends there. Structures are assembled from the same pieces in the same order and come out block for block the same, so a world seed still gives the same world. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`lithostitched_block_swap_table`](#lithostitched_block_swap_table) | Lithostitched 1.4.11 | SERVER | 1.0.49 | opt |
| [`lithostitched_jigsaw_biome_first`](#lithostitched_jigsaw_biome_first) | Lithostitched 1.4.11 | BOTH | 1.1.4 | opt |
| [`lithostitched_template_shuffle_arrays`](#lithostitched_template_shuffle_arrays) | Lithostitched 1.4.11 | SERVER | 1.0.49 | opt |

---

### lithostitched_template_shuffle_arrays

**Since:** 1.0.49 · **Target:** Lithostitched 1.4.11 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`TemplatesShuffleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lithostitched_c49/TemplatesShuffleMixin.java), [`WeightedEntryAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lithostitched_c49/WeightedEntryAccessor.java)

**Lithostitched template pool shuffle without streams.** For every jigsaw connector it places, Lithostitched shuffles the template pool by copying every weighted entry through a stream, drawing one random number per entry, sorting the copies and mapping them through a second stream. The same shuffle now runs on plain arrays: the same random draws in the same order, the same sort keys bit for bit and the same tie order, so every structure is assembled from the same pieces in the same order and the world seed gives the same world.

**Idea:** Collections Of Optimizations (lithostitched.fastTemplateShuffle), idea text only

With Collections Of Optimizations: COO's lithostitched.fastTemplateShuffle makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Lithostitched 1.4.11 (Core Ultra 9 285K): 100,000 random pools shuffled with the switch on and off on twin random sources gave the same pieces in the same order, the same list type and the same random state afterwards; one shuffle of a typical pool 1,442 -> 1,212 ns and 1,545 -> 800 bytes.

---

### lithostitched_block_swap_table

**Since:** 1.0.49 · **Target:** Lithostitched 1.4.11 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`BlockSwapProcessorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lithostitched_c49/BlockSwapProcessorMixin.java)

**Lithostitched block swap processors use a block table.** A Lithostitched block swap processor looks up the id of every block of a structure piece in the registry, then in its id map, and on a match two more times. Each processor now turns its id map into a block-to-block table once, on its first block, and answers each block with one lookup. Pieces come out block for block the same (same blocks, same block properties, same block data); maps the table cannot represent exactly keep the old lookups.

**Idea:** Collections Of Optimizations (lithostitched.cacheBlockSwapMap), idea text only

With Collections Of Optimizations: COO's lithostitched.cacheBlockSwapMap makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Lithostitched 1.4.11 (Core Ultra 9 285K): every block state of the registry through 14 swap maps (unknown ids, an air entry and a hand-made map included) came out the same; 43.3 -> 21.5 ns per processed block (11 -> 15 bytes of short-lived objects per call).

---

### lithostitched_jigsaw_biome_first

**Since:** 1.1.4 · **Target:** Lithostitched 1.4.11 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`JigsawGroundMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/JigsawGroundMixin.java), [`StructurePlaceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/StructurePlaceMixin.java)

**Lithostitched: a jigsaw structure's biome is checked before its ground is measured.** Villages and most structures mods add are tried in every chunk their placement picks. Each try measures the ground under its first piece, which means working out a whole column of terrain, and only then asks whether the biome is allowed; most tries end there. With the switch the column's biomes are looked at first, and a try whose structure is allowed in none of them ends before the measurement. Every structure that was built is still built, at the same place. Needs vanilla_climate_search_trace.

**Idea:** ours

**Measured:** recorded with JFR while a dedicated server pregenerated 2 x 1,024 new chunks in this pack (about 520 mods, Tectonic terrain, C2ME), two runs per setting on a Core Ultra 9 285K (24 cores, 64 GB) that had other work to do as well: jigsaw structures fell from 8.0 % to 4.4 % of the server's CPU samples; 83 to 89 of 100 tries in the Overworld ended at the biome. Runs that also measured the ground for every try that ended there compared 59,506 of them and found none whose structure would have been built.
