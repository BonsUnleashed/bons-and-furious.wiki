# Companions!

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Companions! 1.3.5 (1.3.6 identical)** (mod id `companions`): a dimension's tesla network works out its distances once per burst of changes, just before anything reads, saves or sends them, instead of after every change, so a tesla base that loads with its chunks no longer recomputes the whole network once per block. The friend-or-foe checks of its companions, summons and projectiles follow the same owners in a few local slots instead of building up to six new sets per check. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`companions_owner_walk`](#companions_owner_walk) | Companions 1.3.5 (1.3.6 identical) | BOTH | 1.0.49 | opt |
| [`companions_tesla_lazy_distances`](#companions_tesla_lazy_distances) | Companions 1.3.5 (1.3.6 identical) | SERVER | 1.0.49 | opt |

---

### companions_tesla_lazy_distances

**Since:** 1.0.49 · **Target:** Companions 1.3.5 (1.3.6 identical) · **Side:** SERVER · **Kind:** opt

**Mixins:** [`TeslaNetworkLazyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/companions_coo49/TeslaNetworkLazyMixin.java), [`TeslaDistanceReadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/companions_coo49/TeslaDistanceReadMixin.java), [`TeslaNetworkAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/companions_coo49/TeslaNetworkAccessor.java)

**Companions: tesla network distances are worked out once per burst of changes.** Every change to a dimension's tesla network (a coil, pillar, relay or recall platform that loads, unloads or is connected) makes Companions work out the distances of the whole network again, so a tesla base of N blocks that loads with its chunks costs N full recomputations in one tick. The switch marks the network as changed instead and runs the same recomputation once, right before anything reads, saves or sends a distance or a block leaves the network, so every distance anyone sees is the one Companions computed after the last change. None of Companions' code is copied.

**Idea:** Collections Of Optimizations (companions.deferTeslaRebuild), idea text only

With Collections Of Optimizations: COO's tesla rebuild deferral (MixinCompanionsTeslaNetwork) relies on COO's own per-tick flush (MixinMinecraftServerCompanionsTesla), which COO leaves out next to Bons and Furious, so on its own it would defer rebuilds nothing runs. Bons and Furious leaves the deferral out whenever COO leaves the flush out; this switch rebuilds the distances lazily instead. One log line says so. With Collections Of Optimizations: COO's companions.deferTeslaRebuild makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: 300 random networks, 90,000 changes and 27,038 distance reads answer the same as a recomputation after every change, final distances included; 50 tesla blocks loading 1,122 us -> 387 us, 200 blocks 16.8 ms -> 5.2 ms (Ryzen 9 3900X, interleaved medians).

**Fixed in 1.0.50.** The delayed rebuild runs only on the server thread (a chunk save on another thread, as C2ME makes them, could start it there), and a base whose chunks load a second time keeps the saving.

---

### companions_owner_walk

**Since:** 1.0.49 · **Target:** Companions 1.3.5 (1.3.6 identical) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CompanionsOwnerWalkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/companions_owner_coo49/CompanionsOwnerWalkMixin.java)

**Companions: friend-or-foe checks follow owners without new sets.** Before a companion, summon or projectile of Companions picks or hits a target, the mod checks whether the two are on the same side: it follows each one's owners (projectile to shooter to owner) up to a player and compares them. Each check builds up to six new sets just to remember the entities it has already passed. The switch follows the same owners with the same calls in the same order and keeps the entities it has passed in a few local slots (a longer chain moves on to a set, with no depth limit), so every answer is the same.

**Idea:** Collections Of Optimizations (companions.fastOwnerWalk), idea text only

With Collections Of Optimizations: COO's companions.fastOwnerWalk makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 108,012 random checks (loops, chains up to 111 steps, missing, changing and failing owner lookups) give the same answers, exceptions and calls in the same order; a check between a summon and a mob 419 ns and 1,200 bytes -> 231 ns and 136 bytes, a projectile's owner lookup 69 ns and 240 bytes -> 54 ns and none, an artificial 41-step chain 3,165 ns -> 2,020 ns (Ryzen 9 3900X, interleaved medians).
