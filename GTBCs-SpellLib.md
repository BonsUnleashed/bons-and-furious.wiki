# GTBC's SpellLib

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **GTBC's SpellLib 2.2.0** (mod id `gtbcs_spell_lib`), client-side: the four searches SpellLib runs on every frame for its screen shakes, following screen shakes, screen flashes and power inversions skip their walk over the entities while the world holds none of that kind. These are short-lived entities that spells create, so most of the time there is nothing to find; the camera and the overlays stay exactly as before. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`gtbcs_spell_lib_shake_scan_presence_gate`](#gtbcs_spell_lib_shake_scan_presence_gate) | GTBC's SpellLib 2.2.0 | CLIENT | 1.0.49 | opt |

---

### gtbcs_spell_lib_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** GTBC's SpellLib 2.2.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SpellLibShakeScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/gtbcsspelllib_coo49/SpellLibShakeScanMixin.java)

**GTBC's SpellLib: the screen shake, flash and inversion searches skip their walk while no such effect exists.** On every frame SpellLib searches the entities around you four times (for screen shakes, following screen shakes, screen flashes and power inversions) to shake your camera and draw its screen overlays. These effects are short-lived entities that spells create, and most of the time none exists. vanilla_entity_class_count_layer now counts the four kinds while SpellLib is installed; while your world holds none of a kind, the search for it leaves out its walk over the entities (see vanilla_entity_walk_skip) and finds nothing, as it would have found nothing. With one anywhere in your world, the search for its kind runs in full.

**Idea:** Collections Of Optimizations (gtbcs.cacheShakeScan), idea text only

With Collections Of Optimizations: COO's gtbcs.cacheShakeScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes and the game's own client level (Ryzen 9 3900X): 400 random worlds, 4,000 frames with effects added, moved and removed: the same camera angles bit for bit, the same overlays and the same profiler counts. Per frame with 1,000 pigs around, against SpellLib as shipped (medians of four fresh runs): no effect 8,883 -> 254 ns; with one of each kind 300 blocks away (the searches run in full) 8,860 and 8,926 ns (0.99), and with one of each next to you, where the effects act, 9,546 and 9,588 ns (0.99); SpellLib measured against itself gave 1.00
