# Critters and Companions

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Critters and Companions 2.3.5 (Minecraft 1.20.1)** (mod id `crittersandcompanions`): mobs that avoid red pandas skip the search while their level has none. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`crittersandcompanions_red_panda_gate`](#crittersandcompanions_red_panda_gate) | Critters and Companions 2.3.5 (Minecraft 1.20.1) | BOTH | 1.0.30 | opt |

---

### crittersandcompanions_red_panda_gate

**Since:** 1.0.30 · **Target:** Critters and Companions 2.3.5 (Minecraft 1.20.1) · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixin:** [`AvoidEntityGoalRedPandaMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/AvoidEntityGoalRedPandaMixin.java)

**Critters and Companions: mobs that avoid red pandas skip the search while their level has none.** Critters and Companions makes bees, endermen, iron golems, llamas, polar bears, spiders, vexes and wolves avoid tame, alert red pandas. Every other tick each of these mobs searched a 33 x 7 x 33 area for a red panda. While the mob's level holds no red panda at all, that search can only come back empty, so the goal now answers the way it does after an empty search (nothing to avoid, goal not started) without searching. With a red panda anywhere in the level it runs as before. Requires vanilla_entity_class_count_layer; with that switch off this one changes nothing. -Dbons_and_furious.crittersAndCompanionsRedPandaGate.shadow=true runs the original next to the gate and logs any difference (for testing).

**Measured:** offline on Minecraft's own goal and entity search, 2,000 calls with and without the gate gave the same answers; 709 -> 33 ns and 501 -> 0 bytes per call.
