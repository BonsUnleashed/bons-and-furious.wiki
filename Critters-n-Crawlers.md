# Critters n' Crawlers

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Nine controls for **Critters n' Crawlers 2.2.5** (mod id `cnc`): its 26 field guide handlers, run for every player on every tick, stop at once for animals the player has already met, and on the client they run only for your own player. Sasquatches make their log tag key once and roll their wood knocks on the server only, the caribou dash and Wechuge fog searches are answered at once while the level holds no caribou or Wechuge, and the animation handler returns at once for entities that are not GeckoLib entities. One is a trade-off that ships switched off: sasquatches choose their hidden or visible look every few ticks (up to 0.15 seconds late at the default). One is a gameplay fix that ships switched off: the Sobbing screen effect no longer shuts down other screen effects, such as a spectator's creeper, spider and enderman views, and another player's Sobbing no longer starts or stops it on your screen. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cnc_animation_entity_guard`](#cnc_animation_entity_guard) | Critters n' Crawlers 2.2.5 | BOTH | 1.0.49 | opt |
| [`cnc_caribou_dash_presence_gate`](#cnc_caribou_dash_presence_gate) | Critters n' Crawlers 2.2.5 | BOTH | 1.0.49 | opt |
| [`cnc_constant_tag_keys`](#cnc_constant_tag_keys) | Critters n' Crawlers 2.2.5 | BOTH | 1.0.49 | opt |
| [`cnc_encounter_client_lean`](#cnc_encounter_client_lean) | Critters n' Crawlers 2.2.5 | CLIENT | 1.0.49 | opt |
| [`cnc_encounter_flag_first`](#cnc_encounter_flag_first) | Critters n' Crawlers 2.2.5 | BOTH | 1.0.49 | opt |
| [`cnc_sasquatch_knock_client_skip`](#cnc_sasquatch_knock_client_skip) | Critters n' Crawlers 2.2.5 | CLIENT | 1.0.49 | opt |
| [`cnc_sasquatch_texture_scan_interval`](#cnc_sasquatch_texture_scan_interval) | Critters n' Crawlers 2.2.5 | BOTH | 1.0.49 | change |
| [`cnc_sobbing_shader_own_only`](#cnc_sobbing_shader_own_only) | Critters n' Crawlers 2.2.5 | CLIENT | 1.0.49 | change |
| [`cnc_wechuge_fog_scan_presence_gate`](#cnc_wechuge_fog_scan_presence_gate) | Critters n' Crawlers 2.2.5 | CLIENT | 1.0.49 | opt |

---

### cnc_encounter_flag_first

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`EncounterBeaverMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterBeaverMixin.java), [`EncounterBlackbearMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterBlackbearMixin.java), [`EncounterCaribouMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterCaribouMixin.java), [`EncounterChupacabraMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterChupacabraMixin.java), [`EncounterCougarMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterCougarMixin.java), [`EncounterCoyoteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterCoyoteMixin.java), [`EncounterElkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterElkMixin.java), [`EncounterGiantBoarMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterGiantBoarMixin.java), [`EncounterGooseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterGooseMixin.java), [`EncounterGreywolfMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterGreywolfMixin.java), [`EncounterHarmlessSnakeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterHarmlessSnakeMixin.java), [`EncounterHowlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterHowlerMixin.java), [`EncounterMarmotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterMarmotMixin.java), [`EncounterMouseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterMouseMixin.java), [`EncounterPitViperMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterPitViperMixin.java), [`EncounterRattlesnakeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterRattlesnakeMixin.java), [`EncounterRingtailMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterRingtailMixin.java), [`EncounterSasquatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterSasquatchMixin.java), [`EncounterSkinwalkerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterSkinwalkerMixin.java), [`EncounterSkunkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterSkunkMixin.java), [`EncounterSquonkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterSquonkMixin.java), [`EncounterTurkeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterTurkeyMixin.java), [`EncounterWechugeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterWechugeMixin.java), [`EncounterWendigoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterWendigoMixin.java), [`EncounterWhitetailMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterWhitetailMixin.java), [`EncounterWolverineMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterWolverineMixin.java), [`SquonkCryFirstTestsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/SquonkCryFirstTestsMixin.java)

**Critters n' Crawlers: field guide checks stop at once for animals a player has met.** The mod runs 26 field guide handlers for every player on every tick, on the server and on the client: each searches a 4 block box around the player for its animal (16 of them also build that animal's head item and look through the whole inventory for it, 4 look an advancement up) and only then reads whether the player has already met that animal, and stops if so. With the switch each handler reads that flag first and stops at once for an animal already met; for one not met yet it runs as shipped. The squonk's sobbing touch handler tests its cheap conditions (a living entity on the server without Sobbing) before its search instead of after it. Exact variant: when the player carries the head of an animal already met, Forge no longer gathers capabilities for the throwaway copy of that head item the shipped handler builds every tick to look for it; every flag, item, effect, packet and advancement stays as shipped.

**Idea:** Collections Of Optimizations (cnc.encounterScanInterval), idea text only

With Collections Of Optimizations: COO's cnc.encounterScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handlers with vanilla's entity search, 8,100 random trials over the 26 handlers and the squonk handler (server and client levels; server, local and other players; flags set or not; animals near or far; heads carried; advancements done, not done or not loaded): every flag, packet, effect, exception and profiler count identical with the switch; the 27 handlers per tick for a player who met every animal 11,447.7 ns and 10,512 B -> 789.8 ns and 864 B, for one who met none about the same (11,386.3 -> 11,524.8 ns) (Ryzen 9 3900X, medians).

---

### cnc_encounter_client_lean

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`EncounterClientLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/EncounterClientLeanMixin.java), [`SquonkCryClientMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/SquonkCryClientMixin.java)

**Critters n' Crawlers: the client runs field guide checks only for its own player.** The client ticks every player it can see, and the mod's 26 field guide handlers run for each of them: a 4 block animal search, often an inventory walk, then a flag set in the client's copy of that player's field guide. The server keeps every player's field guide and sends it only to that player, so on the client only the local player's copy is ever read. With the switch the handlers run on the client only for the local player; the squonk's sobbing touch handler, which does nothing on a client level, is left out there. Exact variant: the client's copies of other players' field guide flags are no longer set by the client itself (nothing reads them); the server's flags, packets, toasts and effects are unchanged.

**Idea:** Collections Of Optimizations (cnc.skipClientEncounterScans), idea text only

With Collections Of Optimizations: COO's cnc.skipClientEncounterScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handlers, the same 8,100 trials with both switches on: identical except 323 trials, each another player's client copy of one flag (no packet, item or effect differs); the 26 handlers for another player on the client 7,138.3 ns and 8,424 B -> 368.9 ns and 1,032 B per tick (Ryzen 9 3900X, medians).

---

### cnc_sasquatch_knock_client_skip

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SasquatchKnockClientMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/SasquatchKnockClientMixin.java)

**Critters n' Crawlers: sasquatch wood knocks are rolled on the server only.** Every tick, on the server and on the client, the mod reads 216 blocks around every sasquatch looking for logs and rolls a knock for each log it finds. The knock is played without a player: on the server that reaches every player near, a client level never plays it (it plays only its own player's sounds), so on the client the whole search is wasted. With the switch the client leaves it out; the server's knocks are unchanged. Exact variant: on the client the rolls no longer create their random sources, and a roll that hits no longer draws a seed from the level's random for the silent sound or raises Forge's sound event for it.

**Idea:** Collections Of Optimizations (cnc.skipClientWoodKnockScan), idea text only

With Collections Of Optimizations: COO's cnc.skipClientWoodKnockScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler: 300 server-level calls with 216 block reads in both copies, 300 client-level calls 216 reads -> 0, other mobs untouched; Forge's client level checked to play only its own player's sounds; a client sasquatch tick 23,145.6 ns and 38,105 B -> 6.4 ns and 0 B (Ryzen 9 3900X, medians).

---

### cnc_sasquatch_texture_scan_interval

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** BOTH · **Kind:** change

**Mixin:** [`SasquatchTextureIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/SasquatchTextureIntervalMixin.java)

**Critters n' Crawlers: sasquatches choose their hidden or visible look less often.** Every tick, on the server and on the client, every sasquatch searches a 16 block box for players (twice when none is there) to choose between its visible and its hidden texture. With the switch it chooses on one tick in N (each sasquatch on its own tick) and keeps its texture in between.

**Trade-off** (off by default): a sasquatch can keep its hidden texture up to N - 1 ticks after a player came near, or its visible one up to N - 1 ticks after the last player left (at 4: up to 0.15 seconds). A value of 1 is the original.

**Value:** ticks per texture choice, default 4 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (cnc.sasquatchTextureScanInterval), idea text only

With Collections Of Optimizations: COO's cnc.sasquatchTextureScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler, two copies of 200 random histories of players walking in and out of the box: 80,000 ticks, 78,463 identical, the other 1,537 at most 3 ticks behind (at 2: 563, at most 1), player searches 144,083 -> 36,012; a sasquatch tick 108.0 ns and 352 B -> 31.7 ns and 88 B (Ryzen 9 3900X, medians).

**Ships switched off.** Set the key to `true` to use it.

---

### cnc_sobbing_shader_own_only

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`SobbingShaderOwnMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnc_coo49/SobbingShaderOwnMixin.java)

**Critters n' Crawlers: the Sobbing screen effect no longer removes other screen effects.** The mod's Sobbing screen handler runs on the client for every player the client ticks: for one with Sobbing it starts its crying screen effect when none is active, and for one without Sobbing it shuts down whatever screen effect is active, the creeper, spider and enderman views of a spectator and other mods' effects included, also when that player is not the local one. With the switch it acts only for the local player and shuts down only its own crying effect.

**Gameplay fix** (off by default): other screen effects stay on while you are not sobbing, and another player's Sobbing no longer starts or stops the effect on your screen.

**Idea:** Collections Of Optimizations (cnc.fixSobbingShaderStomp), idea text only

With Collections Of Optimizations: COO's cnc.fixSobbingShaderStomp makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler with a recording renderer, every combination of local or other player, Sobbing, active effect (none, its own, a spectator view, another mod's) and level side, 50 times each: 3,200 runs, every one as the rules say; switch off = the shipped behaviour, switch on: 300 runs differ, each one the fix.

**Ships switched off.** Set the key to `true` to use it.

---

### cnc_constant_tag_keys

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CncSasquatchKnockTagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_constant_tag_keys/CncSasquatchKnockTagMixin.java)

**Critters n' Crawlers sasquatch log tag made once.** Every tick each sasquatch looks at the 216 blocks around it for logs and builds the "minecraft:logs" tag key from text for every block it tests: a location parse, a new key object and a lookup in the game's key table, which hands back the same key object every time. The switch makes that key once and hands the same object back; the block reads, the tag tests, the random knock and its sound are unchanged.

**Idea:** ours

**Measured:** 12,701 -> 1,816 ns and 32,912 -> 80 B per sasquatch tick on JDK 21 (JDK 25: 11,944 -> 1,542 ns), median of 11 interleaved rounds on Core Ultra 9 285K

---

### cnc_animation_entity_guard

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CncEntityGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_guards49/CncEntityGuardMixin.java)

**Critters n' Crawlers animation handler skips plain entities.** The mod's animation handler runs for every living entity of the world on every tick and tests it against its 28 animated entity classes, all of them GeckoLib entities. For an entity that is not a GeckoLib entity none of those tests can match, so the switch lets the handler return at its own first check; GeckoLib entities run it as before. Nothing else is left out: the tests only read the entity.

**Idea:** Collections Of Optimizations (cnc.skipForeignEntityAnimations), idea text only

With Collections Of Optimizations: COO's cnc.skipForeignEntityAnimations makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 6.14 -> 4.53 ns per non-GeckoLib living entity tick on JDK 21 (JDK 25: 5.10 -> 4.53 ns), no allocation either way; median of interleaved rounds on Core Ultra 9 285K

---

### cnc_caribou_dash_presence_gate

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CncCaribouDashGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mod_scan_presence_gates/CncCaribouDashGateMixin.java)

**Critters n' Crawlers: the caribou dash check is answered at once while no caribou exists.** Every tick, for every living entity, Critters n' Crawlers searches a half-block box around it for a dashing caribou that would hurt and push it. vanilla_entity_class_count_layer now counts caribou; while the level holds none, the search is answered the way it ends when it finds nothing (an empty list and the same profiler count) without walking. With a caribou anywhere in the level the search runs as before.

**Idea:** Collections Of Optimizations (cnc.gateCaribouDashScan), idea text only

**Measured:** 186 ns and 206 bytes -> 30 ns and 112 bytes per living entity and tick, 300 mobs around (Ryzen 9 3900X).

---

### cnc_wechuge_fog_scan_presence_gate

**Since:** 1.0.49 · **Target:** Critters n' Crawlers 2.2.5 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`CncFogColorGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/CncFogColorGateMixin.java), [`CncFogDistanceGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/CncFogDistanceGateMixin.java)

**Critters n' Crawlers: the Wechuge fog searches walk no entity sections while no Wechuge exists.** For every fog colour and fog distance event Critters n' Crawlers looks for a Wechuge in a 24 and a 12 block box around the camera. vanilla_entity_class_count_layer now counts them; while the level holds none, the searches are answered without walking the entity sections (see vanilla_entity_walk_skip). The fog is exactly as before; with a Wechuge in the level the searches run in full.

**Idea:** Collections Of Optimizations (cnc.cacheWechugeFogScan), idea text only

**Measured:** 163 and 132 ns (192 bytes each) per fog event for the two boxes with 300 mobs around, 27 and 26 ns (72 bytes) with the switch (Core Ultra 9 285K).
