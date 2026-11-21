# Ars 'n' Spells

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Ars 'n' Spells 3.3.5** (mod id `ars_n_spells`), a gameplay fix that ships switched off: when a player respawns or comes back from the End, the player's per-category spell cooldowns are copied too, through the mod's own save and load, so a death no longer resets them. As shipped only the affinity and progression data is copied: the server clears every cooldown while the client's copy keeps counting. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`arsnspells_keep_cooldowns_on_clone`](#arsnspells_keep_cooldowns_on_clone) | Ars 'n' Spells 3.3.5 | BOTH | 1.0.49 | change |

---

### arsnspells_keep_cooldowns_on_clone

**Since:** 1.0.49 · **Target:** Ars 'n' Spells 3.3.5 · **Side:** BOTH (the copy runs on the server) · **Kind:** change

**Mixin:** [`AnsCloneCooldownsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arsnspells_coo49/AnsCloneCooldownsMixin.java)

**Ars 'n' Spells: spell cooldowns survive a respawn.**

**Gameplay fix** (off by default): Ars 'n' Spells keeps its per-category spell cooldowns on the player, saves them with the player and sends them to the client, but when a player respawns (or comes back from the End) it copies only the affinity and progression data to the new player: every cooldown is cleared on the server while the client's copy keeps counting, so a death hands out a free reset. With this on the cooldowns are copied too, through the mod's own save and load, so they survive a death and the way back from the End as they survive a log-out. None of Ars 'n' Spells' code is copied.

**Idea:** Collections Of Optimizations (arsnspells.carryCooldownsThroughClone), idea text only

With Collections Of Optimizations: COO's arsnspells.carryCooldownsThroughClone makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 2,000 respawns and End returns of players with random cooldowns, affinity levels and cast counts (339 of them without the data on one side): switch off = every cooldown lost (4,465 of them); on = every end tick carried (4,465), the affinity and progression data the same as the original's, nothing copied when one side has no data (19,974 checks, 0 failures).

**Ships switched off.** Set the key to `true` to use it.
