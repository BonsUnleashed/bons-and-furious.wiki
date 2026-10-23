# Subtle Effects

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Subtle Effects 1.15.1-hotfix.1** (mod id `subtle_effects`), all client-side: ambient effects reuse one biome answer per sampled block, the water and lava hooks return early where they would do nothing, and dry chests skip their blocked check. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`subtleeffects_display_tick_biome_reuse`](#subtleeffects_display_tick_biome_reuse) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.45 | opt |
| [`subtleeffects_dry_chest_guard`](#subtleeffects_dry_chest_guard) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.45 | opt |
| [`subtleeffects_idle_fluid_hooks`](#subtleeffects_idle_fluid_hooks) | Subtle Effects 1.15.1-hotfix.1 | CLIENT | 1.0.45 | opt |

---

### subtleeffects_display_tick_biome_reuse

**Since:** 1.0.45 · **Target:** Subtle Effects 1.15.1-hotfix.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`BiomeEffectsBiomeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects/BiomeEffectsBiomeMixin.java), [`FireflyBiomeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/subtleeffects/FireflyBiomeMixin.java)

**Subtle Effects display-tick biome lookups reuse one answer.** For each of the 1,334 random blocks the client picks every tick for ambient particles, Subtle Effects asks for that block's biome once for fireflies and once more for each biome effect (spores, pollen, sculk dust): four full biome zoom computations for one position. Now the first answer of each sample is reused for the other effects, and the first lookups use vanilla_animate_tick_uniform_biome's shortcut for single-biome chunk sections when that switch is on. Biome data only changes between ticks, so every answer is the very same biome object, and nothing is drawn or spawned differently.

**Idea:** Collections Of Optimizations (subtleeffects.displayTickPlan, biome half), idea text only

**Measured:** offline on Subtle Effects' own classes (Core Ultra 9 285K), 480,240 samples identical against the unmodified managers; 947 -> 549 ns per sample (about 0.5 ms per client tick), biome lookups 1.10 M -> 0.44 M.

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
