# Armageddon

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Armageddon 3.3.0b** (mod id `armageddon_mod`): the progression checks it runs on every player every tick, on both sides (the armour-tier gates, the Hollow pickaxe, the Nether gate and others), reuse their advancement ids, tag keys and item id texts instead of rebuilding them from text on every run, so they cost less than half. Its animation handler returns at its first check for entities that are not GeckoLib entities, which none of its 30 animated entity classes can match. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`armageddon_animation_entity_guard`](#armageddon_animation_entity_guard) | Armageddon 3.3.0b | BOTH | 1.0.49 | opt |
| [`armageddon_progression_id_memo`](#armageddon_progression_id_memo) | Armageddon 3.3.0b | BOTH | 1.0.49 | opt |

---

### armageddon_progression_id_memo

**Since:** 1.0.49 · **Target:** Armageddon 3.3.0b · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ArmorGateIdsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/armageddon_coo49/ArmorGateIdsMixin.java), [`EntityGateIdsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/armageddon_coo49/EntityGateIdsMixin.java)

**Armageddon: progression checks reuse their ids.** Armageddon checks every player on every tick, on both sides, against its progression (the armour-tier gates, the enchanted-armour gate, the Hollow pickaxe and the Nether gate; mobs joining a world get the hard-mode check), and each check rebuilt the same ids from text on every run: the keeper's advancement id, the tier's armour tag for each of the four slots and the id text of every worn item for the config lists of extra restricted items. The ids, tag keys and id texts are now made once and handed out again, so the checks cost less than half. Exact variant: the kept ids and id texts are equal to the new copies the mod made (tag keys are the same shared objects either way), so every check gives the same answer.

**Idea:** Collections Of Optimizations (armageddon.cacheProgressionIds), idea text only

With Collections Of Optimizations: COO's armageddon.cacheProgressionIds makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Armageddon 3.3.0b (Core Ultra 9 285K): 6,000 random cases over all 15 checks gave the same results with and without the switch (1,227 scheduled a prevention, 250 failed the same way in both); one player's 14 tick checks 7.39 -> 3.23 us on a server (15.1 -> 3.4 KB) and 13 checks 5.60 -> 2.33 us on a client (11.1 -> 1.4 KB), interleaved medians against the mod as shipped

---

### armageddon_animation_entity_guard

**Since:** 1.0.49 · **Target:** Armageddon 3.3.0b · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ArmageddonEntityGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_guards49/ArmageddonEntityGuardMixin.java)

**Armageddon animation handler skips plain entities.** Armageddon's animation handler runs for every living entity of the world on every tick and tests it against the mod's 30 animated entity classes, all of them GeckoLib entities. For an entity that is not a GeckoLib entity none of those tests can match, so the switch lets the handler return at its own first check; GeckoLib entities run it as before. Nothing else is left out: the tests only read the entity.

**Idea:** Collections Of Optimizations (armageddon.skipForeignEntityAnimations), idea text only

With Collections Of Optimizations: COO's armageddon.skipForeignEntityAnimations makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 5.19 -> 4.53 ns per non-GeckoLib living entity tick on JDK 21 (JDK 25: 5.23 -> 4.53 ns), no allocation either way; median of interleaved rounds on Core Ultra 9 285K
