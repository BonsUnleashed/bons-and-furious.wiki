# Ars Additions

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Ars Additions 1.20.1-1.6.7** (mod id `ars_additions`). One is a gameplay fix that ships switched off: spare charms in the inventory no longer spend charges of the charm you hold or wear (three spare night vision charms made the worn one drain four times as fast). Two are client-side trade-offs that ship switched off: a magelight lantern far from the camera skips the glow particles the game would drop anyway, at the cost of a check that can make a near lantern tick slower, and the glow can be limited to a set distance, which below 32 blocks also hides glow you would have seen. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`arsadditions_charm_held_only_inventory_tick`](#arsadditions_charm_held_only_inventory_tick) | Ars Additions 1.20.1-1.6.7 | BOTH | 1.0.49 | change |
| [`arsadditions_magelight_far_burst_skip`](#arsadditions_magelight_far_burst_skip) | Ars Additions 1.20.1-1.6.7 | CLIENT | 1.0.49 | change |
| [`arsadditions_magelight_particle_distance`](#arsadditions_magelight_particle_distance) | Ars Additions 1.20.1-1.6.7 | CLIENT | 1.0.49 | change |

---

### arsadditions_charm_held_only_inventory_tick

**Since:** 1.0.49 · **Target:** Ars Additions 1.20.1-1.6.7 · **Side:** BOTH · **Kind:** change

**Mixin:** [`AaCharmHeldMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arsadditions_coo49/AaCharmHeldMixin.java)

**Ars Additions: spare charms in the inventory stop draining the one in use.**

**Gameplay fix** (off by default): every charm runs its whole charm routine from the inventory tick, which the game calls for every slot of your inventory, and the routine then looks for the charm of its kind in your main hand, your off hand and your curio slots only. A charm in the inventory can never be the one it finds, so its tick either does nothing or spends a charge of the charm you hold or wear: three spare night vision charms make the worn one drain four times as fast. With this on, a charm's inventory tick runs only while the charm is in your main hand or your off hand; worn charms keep their curio tick. None of Ars Additions' code is copied.

**Idea:** Collections Of Optimizations (arsadditions.skipStowedCharmTick), idea text only

With Collections Of Optimizations: COO's arsadditions.skipStowedCharmTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real charm class: 3,000 inventory ticks of held and stowed charms and of non-living holders: switch off = the charm routine for every living holder; on = only for the stacks in a hand (6,006 checks, 0 failures); three spare charms of the worn kind: 3 charm routines a tick -> 0.

**Ships switched off.** Set the key to `true` to use it.

---

### arsadditions_magelight_far_burst_skip

**Since:** 1.0.49 · **Target:** Ars Additions 1.20.1-1.6.7 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`AaMagelightCullMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arsadditions_coo49/AaMagelightCullMixin.java), [`AaLevelRendererProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arsadditions_coo49/AaLevelRendererProbeMixin.java), [`AaClientLevelProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arsadditions_coo49/AaClientLevelProbeMixin.java)

**Ars Additions: far magelight lanterns skip the glow the game drops anyway.** A lit magelight lantern makes ten glow particles every tick, each with a fresh particle definition, wherever it is, and the game throws away every one of them that is more than 32 blocks from the camera. When every spawn point of the lantern's burst lies beyond that distance, the switch does not build or hand over the burst; the lantern's random numbers are still drawn, so everything else sees the same numbers and nothing on screen changes. It stands aside on the Decreased particle setting, for lanterns on Valkyrien Skies ships, and when another mod has changed how the game adds or drops particles (then the original runs).

**Trade-off** (off by default): the check runs on every lantern tick, so a lantern whose glow it keeps can tick slower than without the switch; worst case a near lantern on the Minimal particle setting, about 55 % slower on a Ryzen 9 3900X, while a far one's tick takes about a third less time. None of Ars Additions' code is copied.

**Idea:** Collections Of Optimizations (arsadditions.magelightParticleDistance, at its default of 32), idea text only

With Collections Of Optimizations: COO's arsadditions.magelightParticleDistance makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real lantern and the game's own particle path: 700 client ticks of 24 lanterns around a moving camera (All, Minimal and Decreased): 11,677 bursts left out, the same particles and every random state as the original after every tick (32,549 checks, 0 failures); one lantern tick against the stock class (Ryzen 9 3900X; 15 rounds, interleaved, median): 50 blocks away 264 ns and 432 B -> 178 ns and 32 B; 6 blocks away on All 257 -> 250 ns, on Minimal 190 ns and 0 B -> 295 ns and 432 B; 50 blocks away on Decreased 281 -> 291 ns, with another mod on the particle path 197 -> 194 ns.

**Ships switched off.** Set the key to `true` to use it.

---

### arsadditions_magelight_particle_distance

**Since:** 1.0.49 · **Target:** Ars Additions 1.20.1-1.6.7 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`AaMagelightDistanceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arsadditions_coo49/AaMagelightDistanceMixin.java)

**Ars Additions: magelight glow only within a set distance.** A lit magelight lantern makes ten glow particles every tick wherever it is. With the switch a lantern whose whole burst lies more than the value's blocks from the camera makes none; the lantern's random numbers are still drawn.

**Trade-off** (off by default): below 32, a lantern between the value and 32 blocks away shows no glow (at 32 only glow the game drops anyway is left out). On the Decreased particle setting, which of the remaining particles the game drops changes too. Lanterns on Valkyrien Skies ships are left as they are. None of Ars Additions' code is copied.

**Value:** blocks from the camera, default 32 (COO's default), range 1-1024

**Idea:** Collections Of Optimizations (arsadditions.magelightParticleDistance), idea text only

With Collections Of Optimizations: COO's arsadditions.magelightParticleDistance makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real lantern and the game's own particle path: at 32, 7,142 bursts left out over 400 ticks of 24 lanterns, none the game would have shown, every kept burst the original's; at 12, 6,481 bursts left out over 300 ticks, 6,437 particles between 12 and 32 blocks not shown (32,549 checks, 0 failures); a far lantern's tick 328 ns and 432 B -> 164 ns and 32 B (Ryzen 9 3900X; 15 rounds, interleaved, median).

**Ships switched off.** Set the key to `true` to use it.
