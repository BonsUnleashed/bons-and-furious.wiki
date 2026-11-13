# Subtle Effects

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls for **Subtle Effects 1.15.1-hotfix.1** (mod id `subtle_effects`), all client-side: ambient effects reuse one biome answer per sampled block, the water and lava hooks return early where they would do nothing, and dry chests skip their blocked check. Since 1.0.49 each ambient block sample reuses the block the game just read, and leaves out the geyser check when no geyser list holds that block or its fluid. Two are trade-offs that ship switched off: finished tickers are removed in one pass, faster when many finish in the same tick but up to 30 percent slower when only a few finish among about a thousand, and whether any special block effect can apply is remembered per block kind, so a change that does not come through Subtle Effects' own block settings is seen only after they are saved again. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`subtleeffects_display_tick_biome_reuse`](#subtleeffects_display_tick_biome_reuse) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.45 | opt |
| [`subtleeffects_display_tick_state_cache`](#subtleeffects_display_tick_state_cache) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.49 | change |
| [`subtleeffects_display_tick_state_plan`](#subtleeffects_display_tick_state_plan) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.49 | opt |
| [`subtleeffects_dry_chest_guard`](#subtleeffects_dry_chest_guard) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.45 | opt |
| [`subtleeffects_idle_fluid_hooks`](#subtleeffects_idle_fluid_hooks) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.45 | opt |
| [`subtleeffects_ticker_removal_drain`](#subtleeffects_ticker_removal_drain) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.49 | change |

---

### subtleeffects_display_tick_biome_reuse

**Since:** 1.0.45 · **Target:** Subtle Effects 1.15.1-hotfix.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`BiomeEffectsBiomeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects/BiomeEffectsBiomeMixin.java), [`FireflyBiomeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects/FireflyBiomeMixin.java)

**Subtle Effects display-tick biome lookups reuse one answer.** For each of the 1,334 random blocks the client picks every tick for ambient particles, Subtle Effects asks for that block's biome once for fireflies and once more for each biome effect (spores, pollen, sculk dust): four full biome zoom computations for one position. Now the first answer of each sample is reused for the other effects, and the first lookups use vanilla_animate_tick_uniform_biome's shortcut for single-biome chunk sections when that switch is on. Biome data only changes between ticks, so every answer is the very same biome object, and nothing is drawn or spawned differently.

**Idea:** Collections Of Optimizations (subtleeffects.displayTickPlan, biome half), idea text only

**Measured:** offline on Subtle Effects' own classes (Core Ultra 9 285K), 480,240 samples identical against the unmodified managers; 947 -> 549 ns per sample (about 0.5 ms per client tick), biome lookups 1.10 M -> 0.44 M.

**Fixed in 1.0.49.** This control kept the last client level in memory after you left a world. It now lets go of it when the level unloads.

---

### subtleeffects_idle_fluid_hooks

**Since:** 1.0.45 · **Target:** Subtle Effects 1.15.1-hotfix.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`LavaSparksIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects/LavaSparksIdleMixin.java), [`WaterSteamIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects/WaterSteamIdleMixin.java)

**Subtle Effects idle water and covered lava hooks return early.** Every ambient sample that lands in water runs Subtle Effects' steam hook, which reads the fluid height, the light and nearby blocks and then does nothing while "steaming water" and "boiling water" are off (the default). Every sample in a lava lake walks a 3 x 3 area of reads before it finds the lava's own top covered and stops. Now the water hook returns at once while both steam settings are off, and the lava hook checks that covered top first. Nothing is drawn or spawned differently; with either steam setting on the water hook runs as before.

**Idea:** Collections Of Optimizations (subtleeffects.idleFluidHooks), idea text only

With Collections Of Optimizations (tested 5.1, client): its option subtleeffects.idleFluidHooks changes the same two fluid handlers. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Subtle Effects' own merged classes (Core Ultra 9 285K), 1,088,368 checks identical against the classes without the switch; water 78.6 -> 12.6 ns per sample, lava sea 428 -> 166 ns (covered lava 383 -> 98 ns, open lava surface 966 -> 1,002 ns).

---

### subtleeffects_dry_chest_guard

**Since:** 1.0.45 · **Target:** Subtle Effects 1.15.1-hotfix.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ChestTickerDryGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects/ChestTickerDryGuardMixin.java)

**Subtle Effects dry chest tickers skip the blocked check.** Subtle Effects ticks every chest near you each tick for its "chests open randomly underwater" effect. A chest that is not underwater ends that tick doing nothing, but first checks whether it is blocked: the block above and a search for a sitting cat, for both halves of a double chest. Now that tick returns before the blocked check when it would return anyway (the chest is not underwater and its animation counters are at zero), unless a debug profiler is counting those searches. Chest animations, sounds and bubbles stay the same.

**Idea:** Collections Of Optimizations (subtleeffects.dryChestTicker), idea text only; the counter and profiler conditions: ours

With Collections Of Optimizations (tested 5.1, client): its option subtleeffects.dryChestTicker changes the same chest tick. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Subtle Effects' own class (Core Ultra 9 285K), 366 chests x 40 ticks identical against the unmodified ticker; a dry storage room 126 -> 77 ns and 36 -> 27 bytes per chest ticker.

---

### subtleeffects_ticker_removal_drain

**Since:** 1.0.49 · **Target:** Subtle Effects 1.15.1-hotfix.1 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`TickerManagerDrainMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects_drain_c49/TickerManagerDrainMixin.java), [`TickerDrainCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects_drain_c49/TickerDrainCountMixin.java)

**Subtle Effects removes finished tickers in one pass.** Every client tick Subtle Effects removes each finished ticker from its ticker list with its own search from the start of the list and a copy of everything behind it, so with thousands of tickers and many finishing at once (farms, fights, busy effect sources, chunks unloading) the clean-up grows with tickers times removals. From 32 finished tickers in one tick they are now removed in one pass over the list that keeps every other ticker in its order; the list afterwards is exactly the one the one-by-one removal leaves (also with duplicates), and tickers of a kind that defines its own equality keep the old removal.

**Trade-off** (off by default): every result is the same as Subtle Effects' own, but the speed depends on the scene: much faster when many tickers finish in the same tick, while a tick with only a few finishing among about a thousand tickers measured up to 30 percent slower in the offline test, so it is left for packs whose effects end in large batches.

**Idea:** Collections Of Optimizations (subtleeffects.leanTickerRemoval), idea text only

With Collections Of Optimizations: COO's subtleeffects.leanTickerRemoval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** per tick with 3,000 tickers and 64 finishing 30.4 -> 15.2 us, with 2,000 and 200 finishing 60.8 -> 22.5 us, with 1,000 and 32 finishing 8.3 -> 6.3 us; with 1,000 tickers and 2 or 16 finishing 1.6 -> 2.3 us and 3.9 -> 5.3 us (slower), with 8 finishing or 3,000 tickers and 16 finishing unchanged; Ryzen 9 3900X, median of 9 alternating JVM rounds

**Ships switched off.** Set the key to `true` to use it.

---

### subtleeffects_display_tick_state_plan

**Since:** 1.0.49 · **Target:** Subtle Effects 1.15.1-hotfix.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`DisplayTickStateCaptureMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects_c49/DisplayTickStateCaptureMixin.java), [`SubtleDisplayTickPlanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects_c49/SubtleDisplayTickPlanMixin.java)

**Subtle Effects: ambient samples skip a second block read and geyser checks that cannot match.** For each of the 1,334 ambient block samples per client tick, Subtle Effects reads the sampled block again although the game read it a moment before, and for every non-air block it asks each of its three geyser kinds whether the block or its fluid is on that geyser's list, reading the block and the fluid there again for each kind. The switch hands Subtle Effects the block the game just read, and asks the three geyser lists once, with one block and one fluid read, before the geyser check: when no list holds the block or its fluid, the check is left out, as it would have done nothing. Every particle, sound, geyser and random number stays the same.

**Idea:** Collections Of Optimizations (subtleeffects.displayTickPlan), idea text only

With Collections Of Optimizations: COO's subtleeffects.displayTickPlan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes with Subtle Effects' real settings (Core Ultra 9 285K): 60 random worlds x 4,000 samples give the same particles, sounds, geyser and ticker records and random numbers on every sample (480,143 checks, 0 failures); one client tick of samples 292.5 -> 264.9 us and 145,414 -> 132,336 bytes (9 rounds, interleaved, median).

---

### subtleeffects_display_tick_state_cache

**Since:** 1.0.49 · **Target:** Subtle Effects 1.15.1-hotfix.1 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`SubtleDisplayTickCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects_c49/SubtleDisplayTickCacheMixin.java), [`TickerInitCacheResetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects_c49/TickerInitCacheResetMixin.java)

**Subtle Effects: special block effects looked up once per block kind.** For every non-air ambient sample Subtle Effects tests all of its special block effects (rails, decorated pots, falling blocks, amethyst, campfires and others) against the block, three of them through its own block lists, and its chest effect asks the level for a block entity. The switch remembers per block kind whether any special effect can apply and skips the tests where none can (the memory is cleared whenever Subtle Effects reloads its effects, which it does when its block settings are saved), and skips the chest check for blocks that have no block entity.

**Trade-off** (off by default): a change to what a special effect reacts to that does not come through Subtle Effects' own block settings reaches block kinds already seen only after those settings are saved again, and the chest check no longer looks at block entities left behind at blocks that have none.

**Idea:** Collections Of Optimizations (subtleeffects.displayTickPlan), idea text only

With Collections Of Optimizations: COO's subtleeffects.displayTickPlan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): the same 60 worlds give the same effects except the documented case (586 special effects left out between a test change and the next reload, the only differences); one client tick of samples with the switch above on 264.9 -> 184.0 us and 132,336 -> 61,705 bytes (9 rounds, interleaved, median).

**Ships switched off.** Set the key to `true` to use it.
