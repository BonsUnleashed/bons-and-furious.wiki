# Reliquary

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Reliquary 2.0.45** (mod id `reliquary`), server-side: the mob-charm check returns at once for mob types that have no charm. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`reliquary_mob_charm_type_gate`](#reliquary_mob_charm_type_gate) | Reliquary 2.0.45 | SERVER | 1.0.46 | opt |

---

### reliquary_mob_charm_type_gate

**Since:** 1.0.46 · **Target:** Reliquary 2.0.45 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`MobCharmItemTypeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/reliquary_charm/MobCharmItemTypeGateMixin.java), [`MobCharmRegistryVersionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/reliquary_charm/MobCharmRegistryVersionMixin.java), [`EntityTypeCharmMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/reliquary_charm/EntityTypeCharmMemoMixin.java)

**Reliquary: the mob-charm tick returns at once for mob types that have no charm.** Reliquary looks at every mob every tick for a player it could be charmed against (its target, its last attacker and five brain memories) before it asks whether the mob's type has a charm at all. For a type without one the whole check can end only without effect, so it now returns at once; the answer is remembered on the entity type and recomputed whenever Reliquary registers a charm. Charmed types run exactly as before. -Dbons_and_furious.reliquaryMobCharmTypeGate.shadow=true repeats Reliquary's own charm lookup next to the gate and logs any difference (for testing).

**Idea:** ours

**Measured:** offline on the real classes, 200 uncharmed + 100 charmed mobs: 24 -> 12 ns per mob tick, with cold caches 167 -> 83 ns; 12,576 checks identical (Ryzen 9 5900X).
