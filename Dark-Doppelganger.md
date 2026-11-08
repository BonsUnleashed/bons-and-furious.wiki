# Dark Doppelganger

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **DarkDoppelganger 9.9.0** (mod id `darkdoppelganger`): on every frame, each boss bar's name is checked piece by piece for the "Dark Doppelganger" prefix as it is read, instead of being turned into a new text string first. A gameplay fix that ships switched off adds each minion the Dark Doppelganger summons to the world once instead of twice, so mods that react to a mob joining the world see it join once and the "UUID of added entity already exists" warning goes away. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`darkdoppelganger_boss_bar_prefix_check`](#darkdoppelganger_boss_bar_prefix_check) | Dark Doppelganger 9.9.0 | CLIENT | 1.0.49 | opt |
| [`darkdoppelganger_single_minion_add`](#darkdoppelganger_single_minion_add) | Dark Doppelganger 9.9.0 | SERVER | 1.0.49 | change |

---

### darkdoppelganger_boss_bar_prefix_check

**Since:** 1.0.49 · **Target:** Dark Doppelganger 9.9.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BossBarNamePrefixMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/darkdoppelganger_coo49/BossBarNamePrefixMixin.java)

**Dark Doppelganger: a lean boss bar name check.** For every boss bar on screen, in every frame, Dark Doppelganger turned the bar's whole name into a new text string just to see whether it starts with "Dark Doppelganger". The name is now compared piece by piece as it is read, without building the string, stopping at the first piece that differs. Names of an unusual kind are checked the old way, and the answer is always the same.

**Idea:** Collections Of Optimizations (darkdoppelganger.leanBossBarNameCheck), idea text only

With Collections Of Optimizations: COO's darkdoppelganger.leanBossBarNameCheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Dark Doppelganger 9.9.0 (Ryzen 9 3900X): 3,000 random names (plain text pieces, translations with arguments, key names, nested parts), also with the language switched in between, gave the same answers; per boss bar per frame 30.8 -> 10.6 ns for the Ender Dragon, 40.4 -> 8.5 ns for a 33-character name, 46.8 -> 12.3 ns for a name with a translated part

---

### darkdoppelganger_single_minion_add

**Since:** 1.0.49 · **Target:** Dark Doppelganger 9.9.0 · **Side:** SERVER · **Kind:** change

**Mixin:** [`SingleMinionAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/darkdoppelganger_coo49/SingleMinionAddMixin.java)

**Dark Doppelganger: each summoned minion joins the world once.** When the Dark Doppelganger summons minions it adds each one to the world twice. The second add fails, but only after Forge has announced the minion's arrival to every mod a second time, and each one logs a "UUID of added entity already exists" warning. With the switch on the second add is left out when the first one worked.

**Gameplay fix** (off by default): mods that react to a mob joining the world (difficulty, traits, loot) see each minion join once instead of twice; the minions themselves are the same.

**Idea:** Collections Of Optimizations (darkdoppelganger.fixDoubleMinionSpawn), idea text only

With Collections Of Optimizations: COO's darkdoppelganger.fixDoubleMinionSpawn makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Dark Doppelganger 9.9.0 (Ryzen 9 3900X): 400 summons with 800 minions: join announcements 1,600 -> 800 and warnings 800 -> 0, every minion and the boss the same; with a mod refusing the first add, the same result with and without the switch

**Ships switched off.** Set the key to `true` to use it.
