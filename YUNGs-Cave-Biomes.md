# YUNG's Cave Biomes

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **YUNG's Cave Biomes 2.0.5** (mod id `yungscavebiomes`). To keep lava out of its Frosted Caves, the mod looks up the biome for every underground fluid level of a new chunk. The look-up is now made only where the fluid is not water already, and the chunks are the same. It needs [`vanilla_climate_search_trace`](Minecraft#vanilla_climate_search_trace). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`yungscavebiomes_frosted_fluid_places`](#yungscavebiomes_frosted_fluid_places) | YUNG's Cave Biomes 2.0.5 | BOTH | 1.1.4 | opt |

---

### yungscavebiomes_frosted_fluid_places

**Since:** 1.1.4 · **Target:** YUNG's Cave Biomes 2.0.5 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`FrostedFluidMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/FrostedFluidMixin.java), [`NoiseChunkMadeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/NoiseChunkMadeMixin.java)

**YUNG's Cave Biomes: no biome look-up for underground water that is water already.** The mod keeps lava out of its Frosted Caves: for each of the some 440 fluid levels of a chunk it looks up the biome and makes the fluid water there. All but one or two of them are water already, and then the look-up changes nothing. With the switch it is only made for the others. Needs vanilla_climate_search_trace.

**Idea:** ours

**Measured:** recorded with JFR while a dedicated server pregenerated 2 x 1,024 new chunks in this pack (about 520 mods, Tectonic terrain, C2ME), two runs per setting on a Core Ultra 9 285K (24 cores, 64 GB) that had other work to do as well: these look-ups fell from 1.3 % to 0.3 % of the server's CPU samples. Runs that made all of them anyway compared 1.9 million fluid places and found 0 differences.
