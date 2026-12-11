# Tons Of Enchants

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Tons Of Enchants 1.0** (mod id `tonsofenchants`): removing a Slowness, Swimmer's Boots or Enhanced Handling modifier that a player does not have no longer reports the attribute changed, so the server no longer resends the player's attributes every tick; the attribute helper looks the attribute up once instead of three times; and the client skips the Frostbite scan, whose mark only exists on the server. One is a fix: the Excavator enchantment forgets players who logged out, so they no longer stay in the server's memory until a restart. One is a trade-off that ships switched off: the 17 player tick enchantments run once per tick instead of twice, so those that act on a timer or at random (Vitality's healing, Nutrition's feeding, Hunger and others) act half as often. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`stale_player_map_purge_tonsofenchants`](#stale_player_map_purge_tonsofenchants) | Tons of Enchants 1.0 | SERVER | 1.0.49 | fix |
| [`tonsofenchants_absent_modifier_removal_skip`](#tonsofenchants_absent_modifier_removal_skip) | Tons Of Enchants 1.0 | BOTH | 1.0.49 | opt |
| [`tonsofenchants_attribute_lookup_once`](#tonsofenchants_attribute_lookup_once) | Tons Of Enchants 1.0 | BOTH | 1.0.49 | opt |
| [`tonsofenchants_frostbite_server_only`](#tonsofenchants_frostbite_server_only) | Tons Of Enchants 1.0 | CLIENT | 1.0.49 | opt |
| [`tonsofenchants_player_tick_end_only`](#tonsofenchants_player_tick_end_only) | Tons Of Enchants 1.0 | BOTH | 1.0.49 | change |

---

### stale_player_map_purge_tonsofenchants

**Since:** 1.0.49 · **Target:** Tons of Enchants 1.0 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`ToeExcavatorMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps_toe/ToeExcavatorMapMixin.java)

**Tons of Enchants forgets players who logged out.** The Excavator enchantment records in a map whether each player is excavating and never removes anyone, so every player who ever used it stayed in the server's memory (inventory, connection and all) until a restart. Now a player's entry goes when they log out, and a respawned player takes over its predecessor's entry under the same entity id (the answer the mod already gave). Players who are online get exactly the same answers.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only

**Measured:** offline on Tons of Enchants 1.0 (Core Ultra 9 285K): four players joining, leaving, respawning and changing dimension: without the fix the map kept 3 entries and 3 of the 4 player objects reachable, with it 1 entry and only the online player; the online players got the same answers.

---

### tonsofenchants_absent_modifier_removal_skip

**Since:** 1.0.49 · **Target:** Tons Of Enchants 1.0 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ToeAttributeInstanceAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tonsofenchants_coo49/ToeAttributeInstanceAccessor.java), [`ToeRemoveAbsentMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tonsofenchants_coo49/ToeRemoveAbsentMixin.java)

**Tons Of Enchants: removing a modifier the player does not have no longer reports the attribute changed.** Slowness, Swimmer's Boots and Enhanced Handling remove their attribute modifier on every player tick, on both sides, from every player who does not have the enchantment, so the modifier is never there; the game still reports the attribute as changed each time, so the server keeps sending the player's attributes to the player and to everyone who can see them. Exact variant: when the modifier is in none of the attribute's modifier lists, the removal is left out. The only difference is that the attribute is no longer reported as changed (no attribute packet, no change notice); its value is still worked out again at the next read, as before, so every modifier and every value stays exactly the same.

**Idea:** Collections Of Optimizations (tonsofenchants.skipAbsentAttributeRemoval), idea text only

With Collections Of Optimizations: COO's tonsofenchants.skipAbsentAttributeRemoval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tons Of Enchants' own helper with the game's attribute code (Ryzen 9 3900X): 300 twin entities and 12,000 steps (the mod's removals and adds, the game's own adds and removals, modifiers put straight into an operation set, same-UUID modifiers of another class) kept the same modifiers, permanent sets and values bit for bit; the 2,975 removals that found nothing were reported changed as shipped and not with the switch. Against the stock classes as the mod's jar ships them, with this group's defaults on, each path in its own JVM: a player without Slowness, server side with the attribute packet the server then builds, 82.7 -> 26.4 ns and 296 -> 48 B per removal; client side 36.2 -> 24.9 ns; the tick the enchantment goes away 153.6 -> 136.7 ns (client 92.6 -> 83.0 ns).

---

### tonsofenchants_attribute_lookup_once

**Since:** 1.0.49 · **Target:** Tons Of Enchants 1.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ToeAttributeLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tonsofenchants_coo49/ToeAttributeLookupMixin.java)

**Tons Of Enchants: the attribute helper looks the attribute up once.** The helper behind the mod's attribute enchantments asks the entity for the same attribute three times to build one answer (the attribute and its value), on every player tick for each of those enchantments. It now asks once and builds the same answer: the game hands out the same attribute object every time.

**Idea:** Collections Of Optimizations (tonsofenchants.leanAttributeLookup), idea text only

With Collections Of Optimizations: COO's tonsofenchants.leanAttributeLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tons Of Enchants' own helper (Ryzen 9 3900X): 1,800 lookups on twin entities (the attribute created, not created yet, or not among the entity's attributes) gave the same answer and created the same attributes; against the stock classes, each path in its own JVM: 54.5 -> 38.5 ns and 128 -> 96 B per lookup, 52.8 -> 47.7 ns when the entity lacks the attribute.

---

### tonsofenchants_frostbite_server_only

**Since:** 1.0.49 · **Target:** Tons Of Enchants 1.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ToeFrostbiteClientMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tonsofenchants_coo49/ToeFrostbiteClientMixin.java)

**Tons Of Enchants: the Frostbite scan runs on the server only.** Frostbite looks at every entity within 10 blocks of every player, on every player tick, for the frostbitten mark its hits leave. Hits are worked out on the server, so the mark only ever exists there, and on the client the scan finds nothing (it only leaves empty data on the entities it looks at). The client now skips the scan; the server runs it as before.

**Idea:** Collections Of Optimizations (tonsofenchants.frostbiteSkipClient), idea text only

With Collections Of Optimizations: COO's tonsofenchants.frostbiteSkipClient makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tons Of Enchants' own Frostbite code (Ryzen 9 3900X): 400 players (client and server levels, the setting on and off): the server scanned as before with the same entity data, the client did not scan. Against the stock classes, each path in its own JVM: a client player with 16 entities around 53.7 -> 2.6 ns per tick without the game's entity search (which costs more), server players unchanged (53.6 -> 50.4 ns).

---

### tonsofenchants_player_tick_end_only

**Since:** 1.0.49 · **Target:** Tons Of Enchants 1.0 · **Side:** BOTH · **Kind:** change

**Mixin:** [`ToeTickEndOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tonsofenchants_coo49/ToeTickEndOnlyMixin.java)

**Tons Of Enchants: player tick enchantments run once per tick.** The mod's 17 player tick enchantments do not check the tick phase, so each one runs twice per tick, at its start and at its end. With the switch on they run once, at the end of the tick.

**Trade-off** (off by default): the enchantments that act on a timer or at random (Vitality's healing, Nutrition's feeding, Hunger, Spilling, Decay, Praise the Sun) act half as often as they do now; the ones that hold a state (Slowness, Swimmer's Boots, Enhanced Handling, Lava Walker, Magnetize, Night Vision, Water Breathing) feel the same.

**Idea:** Collections Of Optimizations (tonsofenchants.singlePhasePlayerTick), idea text only

With Collections Of Optimizations: COO's tonsofenchants.singlePhasePlayerTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the mod's 17 listeners (Ryzen 9 3900X): with the switch each one ran at the end of the tick only; over 1,000 ticks Hunger acted 50 times instead of 100 and Slowness held the same speed at the end of every tick; one player tick of Hunger and Slowness 854.7 -> 456.4 ns and 1,392 -> 744 B.

**Ships switched off.** Set the key to `true` to use it.
