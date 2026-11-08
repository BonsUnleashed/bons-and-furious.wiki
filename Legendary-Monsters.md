# Legendary Monsters

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Legendary Monsters 2.2.2** (mod id `legendary_monsters`; the 1.0.49 controls also 2.2.4). One is a client-side fix: the camera-shake listener no longer throws when there is no local player. Since 1.0.45, also on the client, the camera-shake and camera-zoom searches walk no entity sections while nothing shakes or zooms. Since 1.0.49 each boss's music messages go only to the players whose game holds that boss instead of to every player on the server, and in third person the camera zoom no longer casts eight rays per frame for each nearby boss to get an answer it never uses. A gameplay fix that ships switched off makes the Annihilator Leggings' blast go off on a quarter of hits, as Legendary Monsters means it to, instead of about half. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`legendary_monsters_annihilator_proc_chance`](#legendary_monsters_annihilator_proc_chance) | Legendary Monsters 2.2.2 and 2.2.4 | SERVER | 1.0.49 | change |
| [`legendary_monsters_boss_music_trackers`](#legendary_monsters_boss_music_trackers) | Legendary Monsters 2.2.2 and 2.2.4 | SERVER | 1.0.49 | opt |
| [`legendary_monsters_camera_null_guard`](#legendary_monsters_camera_null_guard) | Legendary Monsters 2.2.2 | CLIENT | 1.0.30 | fix |
| [`legendary_monsters_dead_zoom_skip`](#legendary_monsters_dead_zoom_skip) | Legendary Monsters 2.2.2 (2.2.4 identical) | CLIENT | 1.0.49 | opt |
| [`legendary_monsters_shake_scan_presence_gate`](#legendary_monsters_shake_scan_presence_gate) | Legendary Monsters 2.2.2 | CLIENT | 1.0.45 | opt |

---

### legendary_monsters_camera_null_guard

**Since:** 1.0.30 · **Target:** Legendary Monsters 2.2.2 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`CameraSetupNullGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendarymonsters_c2/CameraSetupNullGuardMixin.java)

**Legendary Monsters: the camera-shake listener no longer throws when there is no local player.** Legendary Monsters' camera listener read the local player's age one line before checking that there is a player, so a camera event without one (possible when another mod renders a world with its own camera) threw an error out of the camera setup. Without a player the listener now does nothing, which is what the rest of it already did in that case; with a player it runs unchanged.

**Measured:** offline on Legendary Monsters' own class: without a player the original throws and the fixed listener returns; with a player both run the same code; switching it off brings the original error back.

---

### legendary_monsters_shake_scan_presence_gate

**Since:** 1.0.45 · **Target:** Legendary Monsters 2.2.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LegendaryMonstersShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_shake_gate/LegendaryMonstersShakeGateMixin.java)

**Legendary Monsters: the camera-shake and camera-zoom searches walk no entity sections while nothing shakes or zooms.** Every frame Legendary Monsters looks for its camera-shake entities within 20 blocks of the player, and in third person for its camera-zoom entities. vanilla_entity_class_count_layer now counts both; while the level holds none of the searched kind, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). Works inside legendary_monsters_camera_null_guard.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option legendarymonsters.cacheShakeScan changes the same searches. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 588 ns (shake) and 401 ns (zoom) per frame with 300 mobs around, 26 and 14 ns with the switch (Core Ultra 9 285K).

---

### legendary_monsters_boss_music_trackers

**Since:** 1.0.49 · **Target:** Legendary Monsters 2.2.2 and 2.2.4 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`BossMusicTrackersMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendarymonsters_c49/BossMusicTrackersMixin.java)

**Legendary Monsters boss music goes to the players near the boss.** Every server tick each Legendary Monsters boss sends a music message (play or stop) to every player on the server, in every dimension, and a player's game acts on it only when it holds that boss. The message now goes, as the same packet, only to the players whose game holds the boss: the players the game already sends that boss's own updates to. Exact variant: players far from the boss or in another dimension no longer get a message their game would ignore.

**Idea:** Collections Of Optimizations (legendarymonsters.bossMusicInterval), idea text only

With Collections Of Optimizations: COO's legendarymonsters.bossMusicInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Legendary Monsters 2.2.2 (Ryzen 9 3900X): 9,000 messages on 3,000 random servers gave every player near the boss exactly the packets it got before and left out 21,894 packets to players without the boss; one message with 20 players online and 4 near 1,175 -> 100 ns, 6,424 -> 376 bytes (8 online, 2 near: 453 -> 78 ns; one player: 67 -> 65 ns).

---

### legendary_monsters_annihilator_proc_chance

**Since:** 1.0.49 · **Target:** Legendary Monsters 2.2.2 and 2.2.4 · **Side:** SERVER · **Kind:** change

**Mixin:** [`AnnihilatorChanceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendarymonsters_c49/AnnihilatorChanceMixin.java)

**Legendary Monsters Annihilator Leggings blast fires on a quarter of hits.** When a player wearing the Annihilator Leggings lands a hit, Legendary Monsters means to set off the leggings' blast, which hurts every creature within three blocks, on 25% of hits. Its test multiplies a random whole number by 100, which overflows, so it passes on about half of all hits. With the switch on, the same single random draw is mapped so that the test passes on 25% of hits.

**Gameplay fix** (off by default): the blast goes off about half as often as now, on a quarter of hits instead of about half.

**Idea:** Collections Of Optimizations (legendarymonsters.fixAnnihilatorProcChance), idea text only

With Collections Of Optimizations: COO's legendarymonsters.fixAnnihilatorProcChance makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Legendary Monsters 2.2.2 (Ryzen 9 3900X): over 1,000,000 rolls the test passed on 49.96% of them stock and on 25.02% with the switch, one random draw per roll in both.

**Ships switched off.** Set the key to `true` to use it.

---

### legendary_monsters_dead_zoom_skip

**Since:** 1.0.49 · **Target:** Legendary Monsters 2.2.2 (2.2.4 identical) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`DeadZoomSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendarymonsters_zoom_c49/DeadZoomSkipMixin.java)

**Legendary Monsters: no camera raycasts whose answer is thrown away.** In third person, Legendary Monsters' dynamic camera zoom asks the game on every frame, for every boss with a camera zoom close enough, how far the camera could move back: eight raycasts through the level. The listener stores that answer and never uses it. The switch answers that one call with 0 without casting the rays; the boss search, the distance test and the zoom itself still run, and the camera ends up exactly where it did.

**Idea:** Collections Of Optimizations (legendarymonsters.skipDeadZoomWork), idea text only

With Collections Of Optimizations: COO's legendarymonsters.skipDeadZoomWork makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): the listener stores the value and never reads it, the game's camera method writes no field, the switch leaves the call out and the runtime flag makes it again; each call left out saved 1,335 ns (eight raycasts of 4-7 blocks through air, 9 rounds, median), per zoom boss in range per frame.
