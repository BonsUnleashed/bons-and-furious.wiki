# Brutality

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **Brutality 0.8.4** (mod id `brutality`; 0.8.5 for the 1.0.49 controls). One is a client-side fix: its throw-animation modifiers no longer keep old player objects, and with them their worlds, after a session ends. Since 1.0.49 loading its seal type no longer throws and catches an exception every time, its effect syncs go only to the players whose game shows the entity, and on the client the miracle blight particle search is left out while no entity is blighted and the sky colour checks look at the level's players only while no black hole or explosion ray exists. A trade-off that ships switched off sends those syncs only for Brutality's own four effects, so values it changes without a sync of their own, such as rage and mana, reach clients at its next own effect change. A gameplay fix that ships switched off makes its tick counters count once per tick instead of twice, so the Sine and Cosine charms and its interface animation run at the speed they were made for. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`brutality_blight_scan_idle_skip`](#brutality_blight_scan_idle_skip) | Brutality 0.8.5 | CLIENT | 1.0.49 | opt |
| [`brutality_effect_sync_own_effects_only`](#brutality_effect_sync_own_effects_only) | Brutality 0.8.5 | SERVER | 1.0.49 | change |
| [`brutality_effect_sync_tracking_scope`](#brutality_effect_sync_tracking_scope) | Brutality 0.8.5 | SERVER | 1.0.49 | opt |
| [`brutality_proximity_scan_presence_gate`](#brutality_proximity_scan_presence_gate) | Brutality 0.8.5 | CLIENT | 1.0.49 | opt |
| [`brutality_seal_type_no_throw`](#brutality_seal_type_no_throw) | Brutality 0.8.5 | BOTH | 1.0.49 | opt |
| [`brutality_tick_counter_phase`](#brutality_tick_counter_phase) | Brutality 0.8.5 | BOTH | 1.0.49 | change |
| [`stale_player_map_purge_brutality`](#stale_player_map_purge_brutality) | Brutality 0.8.4 | CLIENT | 1.0.45 | fix |

---

### stale_player_map_purge_brutality

**Since:** 1.0.45 · **Target:** Brutality 0.8.4 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`BrutalityAnimationHelperMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/BrutalityAnimationHelperMixin.java)

**Brutality's throw animations let go of old players.** Brutality keeps a speed and a mirror modifier per player in two maps that only grow. A returning player (same entity id) takes over the old player's modifiers, as Brutality already did, and the maps are emptied when the session ends, so the old player objects and their worlds can go. A player of a later session with a colliding id no longer inherits stale modifiers.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only

**Measured:** scripted client session on the real classes: the same answers on and off (Core Ultra 9 285K).

---

### brutality_seal_type_no_throw

**Since:** 1.0.49 · **Target:** Brutality 0.8.5 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BrutalitySealTypeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalitySealTypeMixin.java)

**Brutality: loading the seal type capability no longer throws and catches an exception every time.** Brutality saves an entity's seal type under one name and loads it from another, so the name it loads is always empty and every load (each entity with the capability, and on a client every capability sync packet) builds an exception with its stack trace, catches it and sets "no seal". With the switch the empty name gives "no seal" at once, exactly what the exception path ends in; every other name is read as before.

**Idea:** Collections Of Optimizations (brutality.sealTypeNoThrow), idea text only

With Collections Of Optimizations: COO's brutality.sealTypeNoThrow makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutality's own capability, 1,410 names and tag forms: the same seal type and the same exceptions with and without the switch; one load of the capability's own saved tag 1,739.1 ns and 1,032 bytes -> 10.5 ns and 0 bytes (Ryzen 9 3900X).

---

### brutality_tick_counter_phase

**Since:** 1.0.49 · **Target:** Brutality 0.8.5 · **Side:** BOTH · **Kind:** change

**Mixins:** [`BrutalityServerTickPhaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalityServerTickPhaseMixin.java), [`BrutalityClientTickPhaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalityClientTickPhaseMixin.java)

**Brutality: its server and client tick counters count one per tick.** Brutality's tick counters count both halves of every tick, so they run twice as fast as the game: the Sine and Cosine charms' waves and its interface animation run at double speed, and the server sends every player a tick sync packet every 10 ticks instead of every 20.

**Gameplay fix** (off by default): the counters count the end of each tick only, so the charms and the animation run at the speed they were made for and the sync packet goes out every 20 ticks. Set it the same on the server and its clients.

**Idea:** Collections Of Optimizations (brutality.fixDoubleTickCounters), idea text only

With Collections Of Optimizations: COO's brutality.fixDoubleTickCounters makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutality's own handlers, 400 ticks: counters 800 and 40 sync packets per player without the switch, 400 and 20 with it (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.

---

### brutality_blight_scan_idle_skip

**Since:** 1.0.49 · **Target:** Brutality 0.8.5 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`BrutalityEffectCapWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalityEffectCapWatchMixin.java), [`BrutalityBlightScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalityBlightScanMixin.java)

**Brutality: the miracle blight particle search is left out while no entity is blighted.** Twice every client tick Brutality searches every living entity within 50 blocks of the player and asks each one for its effect data, to draw particles around the miracle blighted ones. With the switch Bons and Furious keeps track of which Brutality effect records are blighted (they change only through two methods), and while none is, the search is left out: it could not draw a particle, and its only other trace, the profiler's entity search count, is still counted.

**Idea:** Collections Of Optimizations (brutality.skipIdleBlightScan), idea text only

With Collections Of Optimizations: COO's brutality.skipIdleBlightScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutality's own handler: one call among 60 living entities 3,711.3 ns and 2,952 bytes -> 10.0 ns and 0 bytes, among 300 entities 17,066.4 ns -> 10.8 ns (Ryzen 9 3900X).

---

### brutality_proximity_scan_presence_gate

**Since:** 1.0.49 · **Target:** Brutality 0.8.5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BrutalityProximityGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalityProximityGateMixin.java)

**Brutality: the sky colour checks skip the level's entities while no black hole or explosion ray exists.** Every client tick Brutality walks through every entity of the level up to three times, looking for a black hole, a player holding the Blade of the Ruined King and an explosion ray nearby, to tint the sky and fog. With the switch the walks for black holes and explosion rays are left out while the level holds none of them (counted by Bons and Furious' entity class counts), and the blade walk looks at the level's players only. The sky and fog colours stay the same.

**Idea:** Collections Of Optimizations (brutality.proximityScanInterval), idea text only

With Collections Of Optimizations: COO's brutality.proximityScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutality's own walk tests, 400 random client levels: every answer the same; one client tick's walks among 1,000 entities 48,890.3 ns -> 252.9 ns, among 300 entities 14,664.7 ns -> 261.2 ns (Ryzen 9 3900X).

---

### brutality_effect_sync_tracking_scope

**Since:** 1.0.49 · **Target:** Brutality 0.8.5 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`BrutalitySyncTrackersMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalitySyncTrackersMixin.java), [`BrutalityCoo49ChunkMapAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalityCoo49ChunkMapAccessor.java), [`BrutalityCoo49TrackedEntityAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalityCoo49TrackedEntityAccessor.java)

**Brutality: effect capability syncs go only to the players whose game shows the entity.** For every potion effect added to, removed from or expiring on any entity, Brutality builds a packet of all nine of its entity records and sends it to every player online, although a player's game drops it unless it shows that entity. With the switch the same packet goes to the players tracking the entity (and to the entity itself if it is a player), and is not built at all when nobody sees the entity. Exact variant: players whose game does not show the entity no longer receive the packet they would drop unread.

**Idea:** Collections Of Optimizations (brutality.skipUnwatchedEffectSync), idea text only

With Collections Of Optimizations: COO's brutality.skipUnwatchedEffectSync makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutality's own handler and channel: 600 random servers, every receiving player got the same packet bytes (11,191), 18,725 packets to players without the entity left out; one effect event with 20 players online and none tracking 3,108.5 ns and 5,576 bytes -> 31.6 ns and 120 bytes, with 2 tracking 3,141.5 -> 2,838.6 ns (Ryzen 9 3900X).

---

### brutality_effect_sync_own_effects_only

**Since:** 1.0.49 · **Target:** Brutality 0.8.5 · **Side:** SERVER · **Kind:** change

**Mixin:** [`BrutalitySyncOwnEffectsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutality_coo49/BrutalitySyncOwnEffectsMixin.java)

**Brutality: effect capability syncs only for Brutality's own four effects.** Brutality sends its packet of nine entity records for every potion effect change of any mod, although only its own Miracle Blight, Enraged, The Void and Light Bound effects change what it tracks. With the switch only those four send it.

**Trade-off** (off by default): star, sticky bomb, rage, mana and combo values that Brutality changes without a sync of their own show up on clients at the next Brutality effect change instead of with the next effect change of any kind. Nothing saved changes.

**Idea:** Collections Of Optimizations (brutality.effectSyncOwnEffectsOnly), idea text only

With Collections Of Optimizations: COO's brutality.effectSyncOwnEffectsOnly makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutality's own handler: one effect event of another mod's effect with 20 players online 3,141.4 ns and 5,552 bytes -> 19.7 ns and 80 bytes; Brutality's own effects as before (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
