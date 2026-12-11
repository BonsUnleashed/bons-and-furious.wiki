# Immersive Weathering

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls for **Immersive Weathering 1.20.1-2.0.5** (mod id `immersive_weathering`): on the server, random ticks skip the block growths that can never do anything and draw the chances of the rest in one batch with the same random numbers, area checks walk a cached table of positions in the same shuffled order, and the fluid generators and the moss and crack spread checks run without their temporary objects. On the client, leaf pile tints come from a colour table filled by Immersive Weathering's own formula. Blocks grow, spread and change exactly as before. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`immersiveweathering_area_scan_table`](#immersiveweathering_area_scan_table) | Immersive Weathering 1.20.1-2.0.5 | SERVER | 1.0.49 | opt |
| [`immersiveweathering_fluid_generator_lean`](#immersiveweathering_fluid_generator_lean) | Immersive Weathering 1.20.1-2.0.5 | SERVER | 1.0.49 | opt |
| [`immersiveweathering_growth_roll_batch`](#immersiveweathering_growth_roll_batch) | Immersive Weathering 1.20.1-2.0.5 | SERVER | 1.0.49 | opt |
| [`immersiveweathering_growth_table`](#immersiveweathering_growth_table) | Immersive Weathering 1.20.1-2.0.5 | SERVER | 1.0.49 | opt |
| [`immersiveweathering_leaf_pile_tint_memo`](#immersiveweathering_leaf_pile_tint_memo) | Immersive Weathering 1.20.1-2.0.5 | CLIENT | 1.0.49 | opt |
| [`immersiveweathering_patch_spread_lean`](#immersiveweathering_patch_spread_lean) | Immersive Weathering 1.20.1-2.0.5 | SERVER | 1.0.49 | opt |

---

### immersiveweathering_growth_table

**Since:** 1.0.49 · **Target:** Immersive Weathering 1.20.1-2.0.5 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`BlockGrowthHandlerTableMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_c49/BlockGrowthHandlerTableMixin.java)

**Immersive Weathering block growths without no-op entries.** Immersive Weathering runs its block growths for every random-tick sample of every ticking section, whatever block was sampled: each sample builds a biome lookup, looks its growths up through several maps and runs every growth, including the two frost growths every stone and grass block carries with a chance of 0, which can never do anything. The growths now come from a table per tick source, kept in step with Immersive Weathering's own lists after every reload, without exactly the entries that cannot have any effect; every other growth runs as before, in the same order, with the same arguments and the same world random, so blocks grow, spread and change exactly as without the switch.

**Idea:** Collections Of Optimizations (immersiveweathering.growthTable), idea text only

With Collections Of Optimizations: COO's immersiveweathering.growthTable makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Immersive Weathering 1.20.1-2.0.5 (Ryzen 9 3900X): 400,000 random-tick samples over every tick source (growth lists replaced as a reload does, block_growths on and off, a block that refuses to grow) gave the same growth calls, the same random draws and the same errors with the switch on and off; per sample 50.8 -> 24.9 ns on a surface mix, 49.4 -> 8.2 ns on stone, 246.6 -> 134.9 ns on grass, 11.4 -> 9.1 ns on air.

---

### immersiveweathering_growth_roll_batch

**Since:** 1.0.49 · **Target:** Immersive Weathering 1.20.1-2.0.5 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`LegacyRandomSourceSeedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_c49/LegacyRandomSourceSeedMixin.java)

**Immersive Weathering growth chances roll in one batch.** A grass block carries seventeen of Immersive Weathering's growths and each one draws its own chance from the world's random generator, a guarded update of shared state per draw, almost always to fail. With the switch on (and the growth table on) a run of such chance rolls is drawn from a local copy of the same generator: the same numbers in the same order, and every growth whose roll passes runs exactly as before, from the same state of the generator. Exact variant: the generator's shared state is updated once per run of rolls instead of once per roll; every value drawn and the generator's state afterwards are the same. Where another mod changes how the world's random generator draws, every roll keeps its own draw.

**Idea:** Collections Of Optimizations (immersiveweathering.oneChanceRoll), idea text only; keeping every draw (instead of one roll for the whole row) is ours

**Measured:** offline on Immersive Weathering 1.20.1-2.0.5 (Ryzen 9 3900X): the same 400,000 samples (69,532 passing rolls) gave the same calls, draws and generator state as without the switch; per grass sample 134.9 -> 46.4 ns, on a surface mix 24.9 -> 15.9 ns (both with the growth table on).

---

### immersiveweathering_area_scan_table

**Since:** 1.0.49 · **Target:** Immersive Weathering 1.20.1-2.0.5 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`AreaCheckTableMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_c49/AreaCheckTableMixin.java)

**Immersive Weathering area checks walk a cached offset table.** Before an Immersive Weathering growth spreads it counts similar blocks around it: it builds a list of every position in a box around the block (125 positions at radius 2, 729 at radius 4) through a stream, copies it, shuffles it and then looks at the positions one by one until it can decide. The box is now a table built once per check type, shuffled by replaying the same shuffle with the same seed on index numbers, so the same positions are looked at in the same order with the same rules and the same answer; positions after the decision are no longer built at all.

**Idea:** Collections Of Optimizations (immersiveweathering.areaScan), idea text only

With Collections Of Optimizations: COO's immersiveweathering.areaScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Immersive Weathering 1.20.1-2.0.5 (Ryzen 9 3900X): 100,000 random checks gave the same answers and the same 1,809,712 block reads in the same order; radius 2: 5,056 -> 2,268 ns and 5,688 -> 624 bytes per check, radius 4/2/4: 14,374 -> 6,673 ns and 17,336 -> 1,744 bytes.

---

### immersiveweathering_fluid_generator_lean

**Since:** 1.0.49 · **Target:** Immersive Weathering 1.20.1-2.0.5 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`AdjacentBlocksAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_c49/AdjacentBlocksAccessor.java), [`FluidGeneratorsLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_c49/FluidGeneratorsLeanMixin.java)

**Immersive Weathering fluid generators without per-check allocations.** Every lava and water spread check runs Immersive Weathering's fluid generators (twelve for lava): each check builds a neighbour cache, and each generator a biome lookup, a small object per neighbour lookup and a new position for every side it looks at. The same generators now run in the same order over a plain six-slot neighbour cache, with the same rule tests in the same order (so the same random numbers), the same block reads and placements and the same result; lists holding a generator kind from another mod keep Immersive Weathering's own code.

**Idea:** Collections Of Optimizations (immersiveweathering.leanFluidGenerators), idea text only

With Collections Of Optimizations: COO's immersiveweathering.leanFluidGenerators makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Immersive Weathering 1.20.1-2.0.5 (Ryzen 9 3900X): 60,000 random generator lists (27,456 placed a block, 2,415 with another mod's generator kind, 3,069 with the area not loaded) gave the same result, the same block reads and placements and the same random draws on and off; a 15-generator lava check 825.9 -> 555.8 ns and 3,536 -> 728 bytes when nothing generates, 871.1 -> 593.5 ns when the last generator places a block.

---

### immersiveweathering_leaf_pile_tint_memo

**Since:** 1.0.49 · **Target:** Immersive Weathering 1.20.1-2.0.5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LeafPileTintMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_c49/LeafPileTintMixin.java)

**Immersive Weathering leaf pile tints come from a colour table.** Every tinted face of a leaf pile mixes the leaves' colour with brown by the pile's age, converting both colours to another colour space and back each time, while chunks are being built. The leaves' colour is still looked up for every face (it depends on the biome); the mixed colour is now taken from a table filled by Immersive Weathering's own colour formula, which depends only on that colour and the age, so every face gets the colour it got before.

**Idea:** Collections Of Optimizations (immersiveweathering.leafPileTint), idea text only

With Collections Of Optimizations: COO's immersiveweathering.leafPileTint makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Immersive Weathering 1.20.1-2.0.5 with Moonlight 2.16.19 (Ryzen 9 3900X): 721,006 (colour, age) pairs gave the same colour with the switch on and off, and 800,000 calls from 4 threads at once all gave the right colour; one tinted face 353.9 -> 13.5 ns.

---

### immersiveweathering_patch_spread_lean

**Since:** 1.0.49 · **Target:** Immersive Weathering 1.20.1-2.0.5 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`CrackSpreaderLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_spread_c49/CrackSpreaderLeanMixin.java), [`MossSpreaderLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveweathering_spread_c49/MossSpreaderLeanMixin.java)

**Immersive Weathering's moss and crack spread checks run without temporary objects.** Every random tick and every neighbour change of a moss- or crack-able stone, cobblestone or brick block asks Immersive Weathering whether it should start or keep weathering. Each answer builds a random generator, a map, a shuffled list, an array and a pair per neighbour, and repeats that for weathering neighbours two levels deep. The same answer is now worked out without those objects: the same random numbers in the same order, the same neighbours and the same checks. Exact variant: every answer is the one Immersive Weathering gives; only the order in which the six neighbouring blocks are looked at differs, and looking at a block changes nothing.

**Idea:** Collections Of Optimizations (immersiveweathering.fastSpread), idea text only

With Collections Of Optimizations: COO's MixinCrackSpreader also changes CrackSpreader.getWantedWeatheringState in a way that cannot run together with this switch. While COO's option immersiveweathering.fastSpread is on and COO's own mixin plugin applies it, this switch steps aside; otherwise this switch applies and leaves COO's change out. One log line says which. With Collections Of Optimizations: COO's MixinMossSpreader also changes MossSpreader.getWantedWeatheringState in a way that cannot run together with this switch. While COO's option immersiveweathering.fastSpread is on and COO's own mixin plugin applies it, this switch steps aside; otherwise this switch applies and leaves COO's change out. One log line says which.

**Measured:** one spread check (moss and crack, weathering neighbours two deep, a mixed scene) 535.5 -> 310.9 ns and 997 -> 319 B; Ryzen 9 3900X, median of 9 alternating JVM rounds
