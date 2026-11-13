# Enigmatic Addons

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Enigmatic Addons 1.2.7 (1.2.6 the same)** (mod id `enigmaticaddons`): an entity with no frozen ticks skips the freezing checks and the Frost Protection lookup that Enigmatic Addons runs for every living entity on every tick, since neither can change anything for it. The Annihilating Sword's tick handler, which removes the sword's attack speed bonus from every living entity on every tick, builds that bonus once and reuses it instead of building it anew each time. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`enigmaticaddons_annihilating_sword_bonus_memo`](#enigmaticaddons_annihilating_sword_bonus_memo) | Enigmatic Addons 1.2.7 (1.2.6 the same) | SERVER | 1.0.49 | opt |
| [`enigmaticaddons_idle_frost_skip`](#enigmaticaddons_idle_frost_skip) | Enigmatic Addons 1.2.7 (1.2.6 the same) | BOTH | 1.0.49 | opt |

---

### enigmaticaddons_idle_frost_skip

**Since:** 1.0.49 · **Target:** Enigmatic Addons 1.2.7 (1.2.6 the same) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`EaFrostTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticaddons_coo49/EaFrostTickMixin.java), [`EaFrostEnchantMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticaddons_coo49/EaFrostEnchantMixin.java), [`EaFrostLivingLookMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticaddons_coo49/EaFrostLivingLookMixin.java), [`EaFrostEntityLookMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticaddons_coo49/EaFrostEntityLookMixin.java)

**Enigmatic Addons: freezing checks skipped for entities that are not freezing.** Enigmatic Addons asks every living entity, every tick, whether it can freeze (Minecraft's armour checks, Curios' freeze-immune curios, its own effect, curio and enchantment checks) only to reset frozen ticks the entity might have, and looks up its Frost Protection level only to thaw it. For an entity with no frozen ticks neither can change anything. With the switch both are left out while the entity has no frozen ticks, its class keeps Minecraft's freezing check, only the reviewed checks of Curios, Enigmatic Addons and Blast from the Past are merged into it (checked on the loaded classes) and Curios has no slot update pending; otherwise everything runs as shipped.

**Idea:** Collections Of Optimizations (enigmaticaddons.skipIdleFrostScan), idea text only

With Collections Of Optimizations: COO's enigmaticaddons.skipIdleFrostScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes with Enigmatic Addons', Curios' and Blast from the Past's code merged: 6,000 random cases (plain mobs and a class with its own freezing check, server and client, no, some or full frozen ticks, with and without the Frozen Heart effect, Curios lookups on or off) gave the same frozen ticks, synched data and effects in every one, the check left out exactly where allowed (2,021 times); 1,500 onTick cases the same, the level lookup left out exactly at 0 frozen ticks (733); per idle entity tick the freezing check 61.6 ns and 120 B -> 29.5 ns and 0 B, the level lookup 103.1 -> 100.4 ns and 96 -> 0 B (Ryzen 9 3900X, interleaved medians, no Curios inventory).

---

### enigmaticaddons_annihilating_sword_bonus_memo

**Since:** 1.0.49 · **Target:** Enigmatic Addons 1.2.7 (1.2.6 the same) · **Side:** SERVER · **Kind:** opt

**Mixin:** [`EaSwordBonusMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticaddons_coo49/EaSwordBonusMixin.java)

**Enigmatic Addons: the Annihilating Sword's per-tick cleanup reuses one bonus map.** The Annihilating Sword's tick handler runs for every living entity on every tick and removes the sword's attack speed bonus from each of them, building that bonus anew each time (an id parsed from text, a new modifier, a new map) although it never changes. With the switch the first one built is kept and used for every later removal: the same attribute, id, name, amount and operation, in a map nobody can change.

**Idea:** Collections Of Optimizations (enigmaticaddons.skipUnsetPersistentData), idea text only

With Collections Of Optimizations: COO's enigmaticaddons.skipUnsetPersistentData makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler, twin entities: 6,000 random cases (server removal with and without the bonus or the attack speed attribute, the add branch, client) gave the same attributes, modifiers and saved data in every one, the kept map handed out 3,778 times on the removal branch only; per entity tick 129.2 ns and 600 B -> 34.3 ns and 0 B, the mod's four tick handlers together 300.8 -> 188.9 ns (Ryzen 9 3900X, interleaved medians).
