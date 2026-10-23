# Cable Facades

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Cable Facades 2.1.3** (mod id `cable_facades`): while no facade can exist in a world, its hooks on twelve busy block methods (shape, collision, light and others) skip the facade lookup and give the normal answer at once. The first facade puts every hook back on its full path. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cablefacades_no_facade_fast_exit`](#cablefacades_no_facade_fast_exit) | Cable Facades 2.1.3 | BOTH | 1.0.45 | opt |

---

### cablefacades_no_facade_fast_exit

**Since:** 1.0.45 · **Target:** Cable Facades 2.1.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CfBlockStateBaseGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cablefacades/CfBlockStateBaseGuardMixin.java), [`CfBlockStateGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cablefacades/CfBlockStateGuardMixin.java), [`DimensionDataStorageCacheAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cablefacades/DimensionDataStorageCacheAccessor.java)

**Cable Facades hooks skip their lookup when no facade exists.** Cable Facades hooks twelve of the busiest block methods (shape, collision, light, skylight, solid, occlusion, the appearance and light-emission checks and more). Every call reads and writes a recursion guard and looks for a facade at that position; on a server world that lookup also goes through the world's saved-data table, makes a chunk position and reads two maps, and the light engine pays it twice per light check. Now, while no facade can exist there (the world's facade data is empty, or the client knows of no facade at all), each hook goes straight to the branch it takes when its lookup finds nothing, which is the normal vanilla answer. The first facade puts every hook back on its full path at once, worlds whose data was never loaded load it exactly as before, so every answer is the same.

**Idea:** Collections Of Optimizations (cablefacades.skipGuardWhenEmpty, skipEmptyLookup), idea text only; server worlds and the per-world check: ours

With Collections Of Optimizations (tested 5.1, client): its option cablefacades.skipGuardWhenEmpty answers the same guard reads in the same handlers. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which. A dedicated server keeps this switch (COO's copy is client only).

**Measured:** offline on Cable Facades' own merged classes (Core Ultra 9 285K), 2,751,482 calls identical over all 24,135 block states; against unmodified Cable Facades a light-check mix took 235 -> 168 ns per call on a server world (getLightBlock 516 -> 360 ns, collision 75 -> 38 ns, 33 -> 0 bytes) and 179 -> 167 ns on the client.
