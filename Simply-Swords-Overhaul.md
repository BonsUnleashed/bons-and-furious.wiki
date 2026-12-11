# Simply Swords Overhaul

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Simply Swords Overhaul 1.0.4 (with Simply Swords 1.56.0)** (mod id `simply_swords_overhaul`), all server-side: the timers of the Whisperwind, Storm's Edge and Emberlash dashes and the Stars Edge recall end with the world, so steps still pending no longer keep a closed world in memory and run in the next one, and a recall spot saved in one world is no longer used in another. One is a gameplay fix that ships switched off: a player who leaves during a dash is saved as the rest of the dash would have left them (gravity back on, Whisperwind's dash mark cleared), so they no longer hover after joining again. One is a trade-off that ships switched off: a held Molten Edge renews its buffs only when they have 4 seconds or less left instead of every tick, so a higher buff mostly ends up to a second sooner once the sword is put away or health recovers. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`simplyswordsoverhaul_logout_dash_restore`](#simplyswordsoverhaul_logout_dash_restore) | Simply Swords Overhaul 1.0.4 (with Simply Swords 1.56.0) | SERVER | 1.0.49 | change |
| [`simplyswordsoverhaul_molten_edge_buff_refresh`](#simplyswordsoverhaul_molten_edge_buff_refresh) | Simply Swords Overhaul 1.0.4 (with Simply Swords 1.56.0) | SERVER | 1.0.49 | change |
| [`simplyswordsoverhaul_server_stop_reset`](#simplyswordsoverhaul_server_stop_reset) | Simply Swords Overhaul 1.0.4 (with Simply Swords 1.56.0) | SERVER | 1.0.49 | fix |

---

### simplyswordsoverhaul_server_stop_reset

**Since:** 1.0.49 · **Target:** Simply Swords Overhaul 1.0.4 (with Simply Swords 1.56.0) · **Side:** SERVER · **Kind:** fix

**Mixin:** [`SsoSchedulerStopMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswordsoverhaul_coo49/SsoSchedulerStopMixin.java)

**Simply Swords Overhaul: sword dash and recall timers end with the world.** Simply Swords Overhaul runs every step of its Whisperwind, Storm's Edge and Emberlash dashes and the Stars Edge recall from one timer list on every server tick, and keeps the Stars Edge recall spots and the Whisperwind dash hit lists per player. Nothing empties them when a world closes: steps still pending keep that world (its level and players) in memory and run against it once the next world opened in the same game starts ticking, and a recall spot saved in one world is used by the next Stars Edge use, in whatever world that is. Fix: the timer list, the recall spots and the dash hit lists are emptied when the server stops.

**Idea:** Collections Of Optimizations (simplyswordsoverhaul.resetSchedulerOnServerStop), idea text only

**Measured:** offline on Simply Swords Overhaul 1.0.4 (Ryzen 9 3900X): 2,000 random timer lists (one-shot, repeating, tasks that add tasks) ran exactly as before; a world closed with 10 timers pending and both lists filled: all emptied, no stale timer in the next world (the unchanged mod ran 66 of them there); a server tick against the class as its jar ships it 9.10 -> 9.09 ns with no timer pending, 9.83 -> 9.78 ns with 6.

---

### simplyswordsoverhaul_logout_dash_restore

**Since:** 1.0.49 · **Target:** Simply Swords Overhaul 1.0.4 (with Simply Swords 1.56.0) · **Side:** SERVER · **Kind:** change

**Mixins:** [`SsoSchedulerDashMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswordsoverhaul_coo49/SsoSchedulerDashMixin.java), [`SsoWhisperwindDashMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswordsoverhaul_coo49/SsoWhisperwindDashMixin.java), [`SsoStormsEdgeDashMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswordsoverhaul_coo49/SsoStormsEdgeDashMixin.java), [`SsoEmberlashDashMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswordsoverhaul_coo49/SsoEmberlashDashMixin.java)

**Simply Swords Overhaul: leaving during a dash no longer saves it half done.** The Whisperwind, Storm's Edge and Emberlash dashes turn the player's gravity off and turn it back on a few ticks later, and Whisperwind marks the player as dashing until its dash ends. A player who leaves in between is saved with gravity still off (they hover after joining again) and, for Whisperwind, still marked (the next use ends a dash that is not happening and puts the sword on its full cooldown).

**Gameplay fix** (off by default): when such a player leaves, what the dash would still have undone is undone before the player is saved (gravity back on where the dash turned it off, Whisperwind's dash marks and hit list cleared), and the rest of that dash no longer acts for the player who left. Gravity another mod had turned off stays off.

**Idea:** Collections Of Optimizations (simplyswordsoverhaul.restoreDashStateOnLogout), idea text only

**Measured:** offline on the real sword handlers (Simply Swords Overhaul 1.0.4 on Simply Swords 1.56.0): 3,000 random dashes (re-uses, landings, sneaking, another mod's gravity, kills) with a logout at a random tick or none: every tick the same as without the switch while the player is there; at the logout the player is saved exactly as the rest of the dash would have left them (without the switch: gravity left off in 864 logouts, the dash mark in 341), and nothing of that dash acts on the player afterwards.

**Ships switched off.** Set the key to `true` to use it.

---

### simplyswordsoverhaul_molten_edge_buff_refresh

**Since:** 1.0.49 · **Target:** Simply Swords Overhaul 1.0.4 (with Simply Swords 1.56.0) · **Side:** SERVER · **Kind:** change

**Mixin:** [`SsoMoltenEdgeBuffMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswordsoverhaul_coo49/SsoMoltenEdgeBuffMixin.java)

**Simply Swords Overhaul: Molten Edge renews its buffs when they run low, not every tick.** Below 60% health (80% with one in each hand) a held Molten Edge gives strength, haste and speed for 5 seconds and gives them again on every tick, each time replacing the effect in full: Forge's effect events, the attribute modifiers taken off and put back, an effect packet to the player and an attribute update.

**Trade-off** (off by default): a buff the sword already gave at the same level is renewed only once it has 4 seconds or less left. Held at one level the buffs are the same; once the sword is put away, or the health recovers to a lower level, the higher buff mostly ends up to 1 second sooner, after several level changes within a few seconds up to 5 seconds sooner, and now and then a lower buff the game would have dropped stays on a little longer.

**Idea:** Collections Of Optimizations (simplyswordsoverhaul.leanMoltenEdgeBuffs), idea text only

With Collections Of Optimizations: COO's simplyswordsoverhaul.leanMoltenEdgeBuffs makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real Molten Edge handler (Simply Swords Overhaul 1.0.4 on Simply Swords 1.56.0): 600 random sequences of 360 ticks (health, either or both hands, put away, other effects): the same buffs whenever the sword had been held at one level for 6 seconds; 1,282 stretches with another buff level, 1,278 of them 1 second or shorter, the longest 94 ticks; effect packets 131,117 -> 15,265, ticks with an attribute update 52,108 -> 6,950.

**Ships switched off.** Set the key to `true` to use it.
