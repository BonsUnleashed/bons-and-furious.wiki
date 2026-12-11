# Caster Curios Bonus

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Caster Curios Bonus 1.20.1-1.1.1** (mod id `caster_curios_bonus`), both gameplay fixes that ship switched off: the Eureka charm and the Mind to Matter necklace refresh every wearer on its own countdown, where the one countdown they share for the whole game can leave every wearer but one without a refresh. The necklace's health bonus can also be left to the server alone, instead of your game also working it out from its own copy of your max mana and its own config. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`caster_curios_bonus_mana_to_health_server_only`](#caster_curios_bonus_mana_to_health_server_only) | Caster Curios Bonus 1.20.1-1.1.1 | CLIENT | 1.0.49 | change |
| [`caster_curios_bonus_per_wearer_refresh`](#caster_curios_bonus_per_wearer_refresh) | Caster Curios Bonus 1.20.1-1.1.1 | BOTH | 1.0.49 | change |

---

### caster_curios_bonus_mana_to_health_server_only

**Since:** 1.0.49 · **Target:** Caster Curios Bonus 1.20.1-1.1.1 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`CcbMindToMatterServerOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/castercuriosbonus_coo49/CcbMindToMatterServerOnlyMixin.java)

**Caster Curios Bonus: the Mind to Matter necklace's health bonus is worked out by the server only.**

**Gameplay fix** (off by default): the Mind to Matter necklace turns max mana into max health every 10 ticks. Unlike the Eureka charm it does this on your own game too, from your game's copy of your max mana and your game's own config (which the server never sends), and in single player both sides count the same countdown, so the refresh comes at an uneven pace. With this on your game leaves the necklace's tick out: your max health follows the server's value only, and the server counts alone. The server is not affected. None of Caster Curios Bonus's code is copied.

**Idea:** Collections Of Optimizations (castercuriosbonus.serverOnlyManaToHealth), idea text only

With Collections Of Optimizations: COO's castercuriosbonus.serverOnlyManaToHealth makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 300 players x 30 ticks: on server levels the same countdown, attribute reads and health bonus in both arms; on client levels with this on no count, no attribute read and no client bonus (switch off: all 150 client players counted and refreshed); per necklace tick on the client 19.9 -> 11.6 ns (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.

**Since 1.1.2.** Caster Curios Bonus 1.1.5 and newer work out the necklace's health bonus on the server alone, so on those builds this control stands down with one `INFO` line (`fixed upstream in caster_curios_bonus 1.20.1-1.1.5, stands down`). On older builds it works as before.

---

### caster_curios_bonus_per_wearer_refresh

**Since:** 1.0.49 · **Target:** Caster Curios Bonus 1.20.1-1.1.1 · **Side:** BOTH · **Kind:** change

**Mixins:** [`CcbEurekaPerWearerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/castercuriosbonus_coo49/CcbEurekaPerWearerMixin.java), [`CcbMindToMatterPerWearerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/castercuriosbonus_coo49/CcbMindToMatterPerWearerMixin.java)

**Caster Curios Bonus: the Eureka charm and the Mind to Matter necklace refresh every wearer.**

**Gameplay fix** (off by default): the Eureka charm refreshes its cooldown bonus every 20 ticks and the Mind to Matter necklace its health bonus every 10, but each keeps one countdown for the whole game, shared by everyone who wears one. Whoever's tick reaches the end gets the refresh, so with 2, 4, 5 or 10 wearers the same player always wins and the others never get theirs updated. With this on every wearer is refreshed exactly every 20 (Eureka) or 10 (Mind to Matter) of its own ticks, however many others wear one; the refresh itself is unchanged. None of Caster Curios Bonus's code is copied.

**Idea:** Collections Of Optimizations (castercuriosbonus.perPlayerCurioThrottle), idea text only

With Collections Of Optimizations: COO's castercuriosbonus.perPlayerCurioThrottle makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: 700 random groups of 1 to 10 wearers, some joining and leaving, on server and client levels: switch off = the shared countdown (1,374 of 4,037 wearers never refreshed, in groups of 2, 4, 5, 6, 8 and 10); on = every wearer refreshed exactly every 20 / 10 of its own ticks (60,643 refreshes). The test of a wearer's own ticks costs about 1 ns per worn trinket tick: 21.4 -> 22.5 ns (necklace), 13.8 -> 14.4 ns (charm) (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.

**Since 1.1.2.** Caster Curios Bonus 1.1.5 and newer refresh Eureka and Mind to Matter on each wearer's own schedule, so on those builds this control stands down with one `INFO` line (`fixed upstream in caster_curios_bonus 1.20.1-1.1.5, stands down`). On older builds it works as before.
