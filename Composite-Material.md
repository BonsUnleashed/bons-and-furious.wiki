# Composite Material

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Composite Material 1.3.0** (mod id `composite_material`): every time any creature heals, and mobs that regenerate heal every tick, Composite Material searches 16 blocks around it for every living thing to find players blocking with the Dungeon Shield. The search is now skipped while no player in the world is using the Dungeon Shield; heals, sounds and cancelled heals are unchanged. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`compositematerial_heal_scan_player_gate`](#compositematerial_heal_scan_player_gate) | Composite Material 1.3.0 | BOTH | 1.0.49 | opt |

---

### compositematerial_heal_scan_player_gate

**Since:** 1.0.49 · **Target:** Composite Material 1.3.0 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`HealScanGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/compositematerial_coo49/HealScanGateMixin.java), [`PlayerAddWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/compositematerial_coo49/PlayerAddWatchMixin.java)

**Composite Material's heal handler looks for shield blockers only while someone blocks.** Every time any creature heals (mobs that regenerate do so every tick), Composite Material searches the area 16 blocks around it for every living thing, only to find players who block with the Dungeon Shield, who take the heal. The switch looks at the world's players first: while none of them is using the Dungeon Shield, or the healed one is a player blocking with it, the search could find nobody to act on and is skipped; otherwise it runs as before. Heals, sounds and cancelled heals are unchanged. It stands aside when another mod redirects Forge's entity-tracking call.

**Idea:** Collections Of Optimizations (compositematerial.healPlayersOnly), idea text only

With Collections Of Optimizations: COO's compositematerial.healPlayersOnly makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes, 6,000 random heals and 600 heals during a player's arrival: the same heals, sounds and cancelled heals; with another mod's redirect of the entity-tracking call in place, 2,300 heals: it stood aside, the same results. Against the unmodified HealEvents and entity storage (the classes as shipped, in their own class loader): a heal among 40 armour stands 837.5 -> 14.2 ns, among 3 138.2 -> 13.3 ns; while a player blocks elsewhere 750.7 -> 182.9 ns and 146.2 -> 97.7 ns; standing aside 134.3 -> 75.2 ns; an entity entering a level 273.8 / 211.7 ns (per-round median ratio 1.30, within the noise: the unmodified class against a copy of itself 1.39; Ryzen 9 3900X).
