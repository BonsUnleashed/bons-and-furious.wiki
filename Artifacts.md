# Artifacts

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Artifacts 9.5.16** (mod id `artifacts`): the checks in its living-tick handler run in a cheaper order. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`artifacts_living_tick_order`](#artifacts_living_tick_order) | Artifacts 9.5.16 | BOTH | 1.0.28 | opt |

---

### artifacts_living_tick_order

**Since:** 1.0.28 · **Target:** Artifacts 9.5.16 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ArtifactEventsForgeTickOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/artifacts/ArtifactEventsForgeTickOrderMixin.java)

**Artifacts living-tick checks in a cheaper order.** Artifacts checks the kitty slippers and the umbrella for every living entity every tick. The slippers check scans the last attacker's whole Curios inventory before it tests whether the entity is a creeper, and the umbrella check runs a Curios lookup for every entity in water before the cheap glide tests. Both conditions are side-effect-free tests joined by "and", so the switch asks the cheap ones first: the creeper test first, the water and charm-of-sinking test last. Same branch, same attribute changes, same fall-distance reset.

**Measured:** 1,043,628 in-game checks of the reordered conditions against the original order, all identical (shadow mode, client session with about 510 mods); in the review-8 server profile the two handlers were 0.11% of the server thread.

**Since 1.1.2.** Artifacts 9.5.20 and newer ask the creeper test first and the water and charm of sinking test last themselves (Artifacts pull request 518), so on those builds this control stands down with one `INFO` line (`fixed upstream in artifacts 9.5.20, stands down`). On older builds it works as before.
