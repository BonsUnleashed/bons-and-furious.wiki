# Brutal Bosses

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Brutal Bosses 8.5** (mod id `brutalbosses`), both client-side: dropped items, experience orbs, arrows and other entities that are not alive no longer get boss data on the client, since only living mobs can be bosses. A gameplay fix that ships switched off makes boss bars follow your own sight only: the client stops running the boss bar check, with its sight lines to every boss, for every other player it shows, so another player looking at a boss no longer keeps your bar open. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`brutalbosses_boss_bar_local_player`](#brutalbosses_boss_bar_local_player) | Brutal Bosses 8.5 | CLIENT | 1.0.49 | change |
| [`brutalbosses_living_boss_capability`](#brutalbosses_living_boss_capability) | Brutal Bosses 8.5 | CLIENT | 1.0.49 | opt |

---

### brutalbosses_boss_bar_local_player

**Since:** 1.0.49 · **Target:** Brutal Bosses 8.5 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`BossBarLocalPlayerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutalbosses_coo49/BossBarLocalPlayerMixin.java)

**Brutal Bosses: boss bars follow your own sight.** Brutal Bosses keeps a boss bar on screen for 30 seconds after the boss was last seen. The client ran that check twice per tick for every player it shows, not just for you, and every fifth tick each run cast a sight line from that player to every boss with a bar. With the switch on only your own end-of-tick check runs.

**Gameplay fix** (off by default): another player looking at a boss no longer keeps your boss bar open; it closes 30 seconds after you last saw the boss yourself.

**Idea:** Collections Of Optimizations (brutalbosses.leanBossUiTick), idea text only

With Collections Of Optimizations: COO's brutalbosses.leanBossUiTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutal Bosses 8.5 (Ryzen 9 3900X): with you and 6 other players in view the check ran 560 times in 40 ticks without the switch and 40 times with it, a 14x cut in the sight lines cast per boss bar

**Ships switched off.** Set the key to `true` to use it.

---

### brutalbosses_living_boss_capability

**Since:** 1.0.49 · **Target:** Brutal Bosses 8.5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BossCapabilityAttachMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/brutalbosses_coo49/BossCapabilityAttachMixin.java)

**Brutal Bosses: no boss data on client items, orbs and arrows.** On the client Brutal Bosses attached its boss data to every entity the game builds: dropped items, experience orbs, arrows and so on, although only living mobs can ever be bosses. Now non-living entities on the client get none; mobs, and everything on the server, are handled as before, so boss bars and boss behaviour are unchanged. Exact variant: a non-living client entity asked for its boss data answers "none" instead of "not a boss"; every reader in the mod treats both the same.

**Idea:** Collections Of Optimizations (brutalbosses.skipNonLivingBossCapability), idea text only

With Collections Of Optimizations: COO's brutalbosses.skipNonLivingBossCapability makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Brutal Bosses 8.5 (Ryzen 9 3900X): 24 entity kinds under 4 boss lists gave the same boss data on every living entity and on the server; per item, orb or arrow built on the client 61.0 -> 30.2 ns (496 -> 216 bytes)
