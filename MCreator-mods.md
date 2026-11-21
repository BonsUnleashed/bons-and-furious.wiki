# MCreator mods

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for mods made with MCreator. Two cover five mods: **Born in Chaos 1.7.5, Luminous Beasts 1.2.3, Rustic Engineer 1.1.2, Terramity 0.9.8 and Under the Moon 1.0.5**. One switch covers several of these mods, and each mod is checked on its own. The held-item animation handlers of Born in Chaos, Rustic Engineer, Terramity and Under the Moon return before they copy both hands, and the entity animation handlers of Born in Chaos and Luminous Beasts skip entities that are not GeckoLib entities. Since 1.0.49 a third control covers Cosmic Horizons 0.0.7.3, RealmRPG Quests 0.1.1 and 9 other MCreator mods: reading a player's variables built a new blank copy every time, even when the player had a copy; reads of the fields a blank copy holds as fixed values now share one, and give the same values. On a dedicated server it leaves Another Flashlight Mod's and Cosmic Horizons' procedures as they are, because their code names client classes. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mcreator_animation_entity_guard`](#mcreator_animation_entity_guard) | Born in Chaos 1.7.5, Luminous Beasts 1.2.3 | BOTH | 1.0.45 | opt |
| [`mcreator_item_animation_idle`](#mcreator_item_animation_idle) | Born in Chaos 1.7.5, Rustic Engineer 1.1.2, Terramity 0.9.8, Under the Moon 1.0.5 | BOTH | 1.0.45 | opt |
| [`mcreator_shared_default_player_variables`](#mcreator_shared_default_player_variables) | Cosmic Horizons 0.0.7.3, RealmRPG Quests 0.1.1 and 9 other MCreator mods | BOTH | 1.0.49 | opt |

---

### mcreator_item_animation_idle

**Since:** 1.0.45 · **Target:** Born in Chaos 1.7.5, Rustic Engineer 1.1.2, Terramity 0.9.8, Under the Moon 1.0.5 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BornInChaosItemAnimationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_item_animation/BornInChaosItemAnimationMixin.java), [`RusticEngineerItemAnimationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_item_animation/RusticEngineerItemAnimationMixin.java), [`TerramityItemAnimationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_item_animation/TerramityItemAnimationMixin.java), [`UnderTheMoonItemAnimationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_item_animation/UnderTheMoonItemAnimationMixin.java)

**Born in Chaos, Rustic Engineer, Terramity, Under the Moon: held-item animation handlers return before copying the hands.** Each mod's MCreator item animation handler runs for every player twice a tick and first copies both held stacks (their tags and capabilities), then acts only at the start of the tick while a hand holds a GeckoLib item. It now makes that test on the held stacks first and returns when it fails; otherwise it runs as shipped. Only the two copies, which nothing used, are no longer made. Each mod is checked on its own (an updated mod is left as it ships); Ben's Sharks keeps its own switch.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1): its options borninchaos.skipItemAnimationCopies and terramity.skipItemAnimationCopies skip the same item copies in Born in Chaos and Terramity. While either is on and COO's own mixin plugin applies that copy, this switch steps aside (for all four targets: one key); otherwise this switch applies and leaves COO's copies out. One log line says which.

**Measured:** offline on the transformed classes (Core Ultra 9 285K): abstract runs of all four handlers' bytecode and 16,000 twin-player calls with vanilla and the mods' own items (76,218 checks, 0 differences). Holding a tagged sword and shield: about 1,000 ns and 4.8 KB per call before, 6 ns and none with the switch (Terramity, interpreted on a server: 1,149 -> 63 ns).

---

### mcreator_animation_entity_guard

**Since:** 1.0.45 · **Target:** Born in Chaos 1.7.5, Luminous Beasts 1.2.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BornInChaosEntityGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_entity_guards/BornInChaosEntityGuardMixin.java), [`LuminousBeastsEntityGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_entity_guards/LuminousBeastsEntityGuardMixin.java)

**Born in Chaos and Luminous Beasts: entity animation handlers skip entities that are not GeckoLib entities.** Each mod's MCreator animation handler runs for every living entity on every tick and tests it against every animated entity class of the mod (83 in Born in Chaos, 35 in Luminous Beasts), all GeckoLib entities. For an entity that is not a GeckoLib entity none of those tests can match, so the handler now returns at once; GeckoLib entities and other event types run the handler as before. Each mod is checked on its own: an updated mod is left as it ships while the other keeps it.

**Idea:** ours

With Collections Of Optimizations (tested 5.1): its option borninchaos.skipForeignEntityAnimations skips the same Born in Chaos animation tick. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which. The switch is one key for both targets, so while COO's copy runs it steps aside for Luminous Beasts too.

**Measured:** offline on the transformed classes (Core Ultra 9 285K): abstract runs of both handlers' bytecode, every tested class a GeckoLib entity, dynamic runs with 30 vanilla entity types and the mods' own entities (679 checks, 0 differences). Per entity tick: Born in Chaos 13.4 ns -> 4.5 ns, Luminous Beasts 5.9 ns -> 4.5 ns (Java 21; Java 25: 11.2 / 5.6 -> 4.5).

---

### mcreator_shared_default_player_variables

**Since:** 1.0.49 · **Target:** Cosmic Horizons 0.0.7.3, RealmRPG Quests 0.1.1 and 9 other MCreator mods · **Side:** BOTH · **Kind:** opt

**Mixins:** [`AnotherflashlightmodportPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/AnotherflashlightmodportPvCarrier.java), [`BenssharksPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/BenssharksPvCarrier.java), [`BloblingsGenesisPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/BloblingsGenesisPvCarrier.java), [`BloblingsPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/BloblingsPvCarrier.java), [`BornInChaosV1PvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/BornInChaosV1PvCarrier.java), [`CallOfYucutanPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/CallOfYucutanPvCarrier.java), [`CosmosPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/CosmosPvCarrier.java), [`GoblinsTyrannyPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/GoblinsTyrannyPvCarrier.java), [`LuminousBeastsPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/LuminousBeastsPvCarrier.java), [`ParticlepresetsPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/ParticlepresetsPvCarrier.java), [`RealmrpgQuestsPvCarrier`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_pv_c49/RealmrpgQuestsPvCarrier.java)

**MCreator mods share one blank player-variables object for their reads.** Mods made with MCreator read a player's variables as "the player's copy, or else a new blank one", and the blank one is built on every read even when the player has a copy (Cosmic Horizons' has 31 fields). The switch changes each read of a field that a blank copy always holds as a fixed value so that it takes one shared blank copy; every other use still builds its own. A read gives the same value as before. On a dedicated server Another Flashlight Mod's and Cosmic Horizons' procedures are left as they are: their code names client classes, so they cannot be rewritten there; on the client and in singleplayer they are changed too.

**Idea:** Collections Of Optimizations (mcreator.shareDefaultPlayerVariables), idea text only

**Measured:** offline on 11 MCreator mods (Ryzen 9 3900X): 1,015 read sites changed, 63 read procedures gave the same answers in 504 runs; a Cosmic Horizons read 2,015 -> 1,575 ns interpreted, 132 -> 88 ns compiled by the quick JIT tier, 480 -> 240 bytes; no change once the optimizing JIT has compiled the procedure (it already drops the blank copy there).
