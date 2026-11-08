# Marium's Soulslike Weaponry

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Marium's Soulslike Weaponry 1.4.10** (mod id `soulsweapons`): the despawn timer check (the Chungus Tonic countdown) that runs on every entity of the world on every tick reads the timer without writing "despawn_timer: 0" into every entity that has none, and its checks for Better Combat and Epic Fight, asked on every equipment lookup of every player, are answered once from Forge's mod list. Every answer stays the same; entities without a timer simply no longer carry that entry, in memory or in saved chunks. The third is a trade-off that ships switched off: an entity at 0 posture no longer works out its maximum posture on every tick (for a player on a server, that also stops a packet on every tick), but a player's posture bar stays empty until the first posture hit. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`soulsweapons_despawn_timer_no_write`](#soulsweapons_despawn_timer_no_write) | Marium's Soulslike Weaponry 1.4.10 (1.4.8 the same code) | SERVER | 1.0.49 | opt |
| [`soulsweapons_idle_posture_max_skip`](#soulsweapons_idle_posture_max_skip) | Marium's Soulslike Weaponry 1.4.10 (1.4.8 the same code) | BOTH | 1.0.49 | change |
| [`soulsweapons_mod_presence_memo`](#soulsweapons_mod_presence_memo) | Marium's Soulslike Weaponry 1.4.10 (1.4.8 the same code) | BOTH | 1.0.49 | opt |

---

### soulsweapons_despawn_timer_no_write

**Since:** 1.0.49 · **Target:** Marium's Soulslike Weaponry 1.4.10 (1.4.8 the same code) · **Side:** SERVER · **Kind:** opt

**Mixins:** [`SoulsDespawnTimerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/soulsweapons_coo49/SoulsDespawnTimerMixin.java), [`SoulsEntityPeekMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/soulsweapons_coo49/SoulsEntityPeekMixin.java)

**Soulslike Weaponry: the despawn timer is read without writing to every entity.** Soulslike Weaponry checks a "despawn timer" (the Chungus Tonic countdown) on every entity of the world on every tick, and that check writes "despawn_timer: 0" into every entity that has no timer, creating a Forge data compound for items, arrows and experience orbs that had none. The check now reads the timer without writing it: an entity without one answers 0, exactly as before, and an entity with one answers its value. Players and entity classes with their own data getter are asked as before. Exact variant: entities without a despawn timer no longer get "despawn_timer: 0" (and entities nothing else writes Forge data to no longer get an empty ForgeData compound) in memory and in saved chunks; every answer is unchanged.

**Idea:** Collections Of Optimizations (soulsweapons.leanDespawnTimer), idea text only

With Collections Of Optimizations: COO's soulsweapons.leanDespawnTimer makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Soulslike Weaponry 1.4.10 against its unmodified class (Ryzen 9 3900X): 6,000 random entities (items, zombies, players, a class with its own data getter; no data, other keys, timers of every kind including text and non-integer numbers) gave the same answers, the data equal except the missing despawn_timer: 0; a read 24.6 -> 5.2 ns for an item without data, 24.9 -> 10.2 ns with other data, 25.3 -> 11.4 ns with a running timer, a mixed world 28.1 -> 13.6 ns, a player 5.19 -> 5.19 ns.

---

### soulsweapons_idle_posture_max_skip

**Since:** 1.0.49 · **Target:** Marium's Soulslike Weaponry 1.4.10 (1.4.8 the same code) · **Side:** BOTH · **Kind:** change

**Mixin:** [`SoulsPostureIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/soulsweapons_coo49/SoulsPostureIdleMixin.java)

**Soulslike Weaponry: skip the maximum posture of entities at 0 posture.** Every living entity works out its maximum posture on every tick, on both sides, to see whether its posture is broken, even when its posture is 0 and nothing can break; for every player on a server that also writes the value into the player's data and sends it to the player's game, one packet per player per tick. With the switch on the maximum is only worked out once the entity has taken posture damage.

**Trade-off** (off by default): a player's maximum posture is sent when posture damage is taken instead of every tick (the posture bar is empty until then), an entity's posture bonus attribute is created on its first posture hit instead of its first tick, and an entity whose posture bonus is so negative that its maximum drops below 0 is no longer broken on every tick at 0 posture.

**Idea:** Collections Of Optimizations (soulsweapons.skipIdlePostureMax), idea text only

With Collections Of Optimizations: COO's soulsweapons.skipIdlePostureMax makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Soulslike Weaponry 1.4.10 against its unmodified class (Ryzen 9 3900X): 6,000 random entity ticks identical whenever the posture is above 0 or posture is off for the entity, and at 0 posture different only as said above; the tick of a 0-posture zombie 218 -> 200 ns, of a 0-posture player 264 -> 223 ns.

**Ships switched off.** Set the key to `true` to use it.

---

### soulsweapons_mod_presence_memo

**Since:** 1.0.49 · **Target:** Marium's Soulslike Weaponry 1.4.10 (1.4.8 the same code) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`SoulsModPresenceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/soulsweapons_coo49/SoulsModPresenceMixin.java)

**Soulslike Weaponry: installed-mod checks answered once.** Soulslike Weaponry asks Forge's mod list whether Better Combat or Epic Fight is installed inside its equipment-slot hook, so the question is asked on every equipment lookup of every player, and its item models ask it for other mods. The answer for a mod name is now kept with the mod list it came from and used again while Forge still holds that list, which never changes once the game has started, so every answer is the same as before.

**Idea:** Collections Of Optimizations (soulsweapons.cacheModPresence), idea text only

With Collections Of Optimizations: COO's soulsweapons.cacheModPresence makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline against the unmodified class with 500 mods listed (Ryzen 9 3900X): 20,000 random asks, with the mod list swapped and removed, gave the same answers; the equipment-hook question 14.1 -> 4.5 ns with Better Combat present, 20.0 -> 4.5 ns with Epic Fight, 15.8 -> 4.5 ns with neither.
