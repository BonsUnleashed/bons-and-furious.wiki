# More Relics

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **More Relics 1.7.7** (mod id `morerelics`): a delayed relic effect (Twin Fangs' second hit, Gravitum Strider's clouds) that schedules another one no longer breaks the server tick, and pending effects and the Twin Fangs strike flag are cleared when the server stops, so they no longer keep a closed single-player world in memory, run in the next world opened or leave Twin Fangs switched off until the game restarts. To list a player's equipped relics, More Relics now builds Curios' combined view of the curio slots once per scan, when no slot change is pending, instead of twice for every slot it reads. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`morerelics_delayed_task_safety`](#morerelics_delayed_task_safety) | More Relics 1.7.7 (and 1.7.6) | SERVER | 1.0.49 | fix |
| [`morerelics_equipped_curios_hoist`](#morerelics_equipped_curios_hoist) | More Relics 1.7.7 (1.7.6 the same code), Curios API 5.14.1 | BOTH | 1.0.49 | opt |

---

### morerelics_delayed_task_safety

**Since:** 1.0.49 · **Target:** More Relics 1.7.7 (and 1.7.6) · **Side:** SERVER · **Kind:** fix

**Mixin:** [`MrDelayedTasksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/morerelics_coo49/MrDelayedTasksMixin.java)

**More Relics: delayed tasks survive a task that schedules one, and end with the world.** More Relics runs its delayed effects (Twin Fangs' second hit, Gravitum Strider's clouds) from one list on every server tick. A delayed effect that schedules another one breaks that walk with an error in the server tick, and nothing ever empties the list, so effects still pending when a single-player world closes keep that world in memory and run in the next world opened in the same game (and a dropped Twin Fangs strike switches Twin Fangs off until the game restarts). Fix: each tick walks the list as it was when the tick began (the same effects in the same order; one scheduled during the walk starts on the next tick), and the list and the Twin Fangs strike flag are cleared when the server stops.

**Idea:** Collections Of Optimizations (morerelics.safeDelayedTasks), idea text only

With Collections Of Optimizations: COO's morerelics.safeDelayedTasks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on More Relics 1.7.7 (Ryzen 9 3900X): 4,000 random task lists ran exactly as before, and the 734 with a task that schedules another (each broke the original's tick) ran it on the next tick; 6 tasks pending at a server stop were dropped and the Twin Fangs flag reset, none ran afterwards; a tick with 3 tasks pending 6.27 -> 6.19 ns, with none 3.78 -> 3.79 ns.

---

### morerelics_equipped_curios_hoist

**Since:** 1.0.49 · **Target:** More Relics 1.7.7 (1.7.6 the same code), Curios API 5.14.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MrEquippedHoistMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/morerelics_coo49/MrEquippedHoistMixin.java)

**More Relics: the relic slot scan builds the combined curio inventory once.** To list a player's equipped relics (three screen overlays every frame and many attack and damage checks), More Relics asks Curios for a fresh combined view of all curio slots twice for every slot it reads. When nothing in the inventory can change during the scan (Curios' own inventory with no slot change pending, checked through the Curios presence layer), the scan now builds that view once and reads every slot through it; otherwise it runs as before. The relics found are the same.

**Idea:** Collections Of Optimizations (morerelics.hoistEquippedCurios), idea text only

With Collections Of Optimizations: COO's morerelics.hoistEquippedCurios makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on More Relics 1.7.7 with Curios 5.14.1 (Ryzen 9 3900X): 4,000 random curio inventories gave the same relics (the same stack objects) and slot state; a scan of 6, 12 and 30 slots 664 -> 92 ns, 1,257 -> 112 ns and 3,012 -> 166 ns (6,912 -> 192 bytes for 30 slots); where it runs as before (another mod's own slot type, or the presence layer off) 720 -> 721 ns and 722 -> 703 ns for 6 slots.
