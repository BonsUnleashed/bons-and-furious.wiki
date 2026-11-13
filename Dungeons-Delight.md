# Dungeons Delight

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Dungeons Delight 1.2.10** (mod id `dungeonsdelight`; the 1.0.49 controls also 1.3.1). One is a fix: a Monster Yam's summoned zombie is added to the world once on Hard, not twice. Since 1.0.49 a second fix stops Tenacity from crashing the game with a division by zero at certain food levels, and monster effects such as Tenacity and Ravenous Rush check first whether their normal version is there to swap out, instead of searching all of the holder's effects every tick. A gameplay fix that ships switched off lets each player under Tenacity heal on their own interval instead of the interval of whoever used it last. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`dungeonsdelight_monster_effect_lookup`](#dungeonsdelight_monster_effect_lookup) | Dungeons Delight 1.2.10 and 1.3.1 | BOTH | 1.0.49 | opt |
| [`dungeonsdelight_tenacity_per_player_interval`](#dungeonsdelight_tenacity_per_player_interval) | Dungeons Delight 1.2.10 and 1.3.1 | SERVER | 1.0.49 | change |
| [`dungeonsdelight_tenacity_zero_interval_guard`](#dungeonsdelight_tenacity_zero_interval_guard) | Dungeons Delight 1.2.10 and 1.3.1 | BOTH | 1.0.49 | fix |
| [`dungeonsdelight_yam_single_add`](#dungeonsdelight_yam_single_add) | Dungeons Delight 1.2.10 | BOTH | 1.0.30 | fix |

---

### dungeonsdelight_yam_single_add

**Since:** 1.0.30 · **Target:** Dungeons Delight 1.2.10 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`YamSingleAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_c2/YamSingleAddMixin.java)

**Dungeons Delight: a Monster Yam's summoned zombie is added to the world once on Hard, not twice.** On Hard difficulty the Monster Yam added each rotten zombie it summons to the world a second time. The second attempt can never succeed, but it still ran every mod's "entity joined the world" handlers again for a zombie that was already there (and the add hooks of mods such as Cupboard, Radium and Valkyrien Skies), and then logged "UUID of added entity already exists". The second attempt is now skipped when the first one added that zombie; if the first one was refused, the second still runs as before. Below Hard nothing changes.

**Measured:** offline: the Monster Yam's own tick routes its two adds through the fix in order; over 256 summon loops (every first-add outcome, Hard and not, switch on and off) the second add was skipped exactly after a successful first add. With Collections Of Optimizations (tested 4.6): its options dungeonsdelight.noDuplicateZombieAdd and dungeonsdelight.leanYamAura patch the same tick. While either is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which (since 1.0.36).

---

### dungeonsdelight_tenacity_zero_interval_guard

**Since:** 1.0.49 · **Target:** Dungeons Delight 1.2.10 and 1.3.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`TenacityZeroIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_coo49/TenacityZeroIntervalMixin.java)

**Dungeons Delight: Tenacity no longer crashes the game at certain food levels.** Tenacity decides on every tick whether to heal by dividing the effect's remaining time by (3 x the food level of the player who last used it, minus 2 x the effect's level). When those two are equal (Tenacity IV at food 2, VII at food 4, X at food 6, and on the client Tenacity XI at any food) it divides by zero and the game stops with a ticking entity error. The switch treats that one case as "heal on every tick", the value the formula comes closest to; every other case runs Dungeons Delight's own formula. None of Dungeons Delight's code is copied.

**Idea:** Collections Of Optimizations (dungeonsdelight.perPlayerTenacityInterval), idea text only

With Collections Of Optimizations: COO's dungeonsdelight.perPlayerTenacityInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: of 295,680 time / level / interval inputs, the 4,620 that divide by zero crash with the switch off and heal with it on; the other 291,060 give the same answer both ways.

---

### dungeonsdelight_monster_effect_lookup

**Since:** 1.0.49 · **Target:** Dungeons Delight 1.2.10 and 1.3.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`MonsterEffectLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_coo49/MonsterEffectLookupMixin.java), [`LivingEntityEffectsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_coo49/LivingEntityEffectsAccessor.java)

**Dungeons Delight: monster effects skip their search when there is nothing to swap.** On every tick each monster effect (Tenacity, Ravenous Rush and the others) searches all of its holder's effects for its normal version, to swap that out; nearly always there is none. The switch first asks the holder's effect list whether the normal version is there at all, and returns at once when it is not; otherwise Dungeons Delight's own code runs unchanged. A holder whose class hands out its effects its own way always runs the original. None of Dungeons Delight's code is copied.

**Idea:** Collections Of Optimizations (dungeonsdelight.leanMonsterEffectSwap), idea text only

With Collections Of Optimizations: COO's dungeonsdelight.leanMonsterEffectSwap makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: 20,000 random holders (6,299 with the normal version, every tenth handing out its effects its own way) end with the same effects; one tick of a holder with 3 effects and no normal version 33.2 ns and 32 bytes -> 9.1 ns and none (Ryzen 9 3900X, interleaved medians).

---

### dungeonsdelight_tenacity_per_player_interval

**Since:** 1.0.49 · **Target:** Dungeons Delight 1.2.10 and 1.3.1 · **Side:** SERVER · **Kind:** change

**Mixins:** [`TenacityIntervalRecordMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_coo49/TenacityIntervalRecordMixin.java), [`MobEffectInstanceTenacityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_coo49/MobEffectInstanceTenacityMixin.java), [`LivingEntityTenacityIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_coo49/LivingEntityTenacityIntervalMixin.java)

**Dungeons Delight: each player heals on their own Tenacity interval.**

**Gameplay fix** (off by default): Tenacity heals its holder on an interval of 3 x their food level, but Dungeons Delight keeps that interval in one place shared by everyone, so with two or more players under Tenacity each heals on the interval of whoever used it last. With this on each player heals on their own food level's interval. Mobs, and a player whose Tenacity was loaded from a save and has not healed yet, keep the shared interval as before. None of Dungeons Delight's code is copied.

**Idea:** Collections Of Optimizations (dungeonsdelight.perPlayerTenacityInterval), idea text only

With Collections Of Optimizations: COO's dungeonsdelight.perPlayerTenacityInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: two players with intervals 18 and 30 over 600 ticks heal 20 and 20 times with the switch off (both on the last interval written) and 33 and 20 times with it on; a mob keeps the shared interval; four more interval pairs and effect levels behave the same way.

**Ships switched off.** Set the key to `true` to use it.
