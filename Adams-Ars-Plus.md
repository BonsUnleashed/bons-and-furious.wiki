# Adam's Ars Plus

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Adam's Ars Plus 1.20.1-5.0.3** (mod id `adamsarsplus`): Disruption reads its victim's effect list in place instead of copying the whole list for every effect, with the same removals in the same order. A gameplay fix that ships switched off makes Disruption remove every beneficial effect: as shipped it skips about every other one and keeps the victim's other effects from counting down that tick. Two are trade-offs that ship switched off: the Flame Deity aura can look for creatures to mark every few ticks instead of every tick (a creature is marked up to half a second later at the default), and its search can run on the server only (on the holder's own screen, fire-immune creatures then burn without visible flames). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`adamsarsplus_disruption_clean_purge`](#adamsarsplus_disruption_clean_purge) | Adam's Ars Plus 1.20.1-5.0.3 | BOTH | 1.0.49 | change |
| [`adamsarsplus_disruption_lean_walk`](#adamsarsplus_disruption_lean_walk) | Adam's Ars Plus 1.20.1-5.0.3 | BOTH | 1.0.49 | opt |
| [`adamsarsplus_flame_aura_interval`](#adamsarsplus_flame_aura_interval) | Adam's Ars Plus 1.20.1-5.0.3 | BOTH | 1.0.49 | change |
| [`adamsarsplus_flame_aura_server_only`](#adamsarsplus_flame_aura_server_only) | Adam's Ars Plus 1.20.1-5.0.3 | CLIENT | 1.0.49 | change |

---

### adamsarsplus_disruption_lean_walk

**Since:** 1.0.49 · **Target:** Adam's Ars Plus 1.20.1-5.0.3 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`AapDisruptionLeanWalkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/adamsarsplus_coo49/AapDisruptionLeanWalkMixin.java)

**Adam's Ars Plus: Disruption walks the effect list without copying it.** Disruption ticks every tick and, for every effect the victim has, copies the whole effect list into a new list through a stream to read one entry by its index (twice when the entry is beneficial: once to test it, once to remove it). The switch visits the same index in the same order on the same live list, re-reads its size before every step as the original does, tests the same effect and calls the same removal: the same removals in the same order (the effects the shrinking index skips included), without the copies. A creature whose class answers its own effect list runs the original.

**Idea:** Collections Of Optimizations (adamsarsplus.leanDisruptionPurge, its list-copy part), idea text only

With Collections Of Optimizations: COO's adamsarsplus.leanDisruptionPurge makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real effect class and the game's effect tick: 1,500 victims with random effects (removals a listener cancels included): the same 2,917 removal calls in the same order, the same effects left; 4,500 effect ticks of twin victims: the same events, effects and durations, the 3,881 effect ticks the original's tick loses after a removal lost in both (19,516 checks, 0 failures); a Disruption tick on a victim with 8 harmful effects, against the stock class, 467.3 ns and 1,800 B -> 86.7 ns and 0 B; a creature class that answers its own effect list runs the original: 472.2 -> 478.6 ns (Core Ultra 9 285K; 15 rounds, interleaved, median).

---

### adamsarsplus_disruption_clean_purge

**Since:** 1.0.49 · **Target:** Adam's Ars Plus 1.20.1-5.0.3 · **Side:** BOTH (the effects are removed on the server) · **Kind:** change

**Mixins:** [`AapDisruptionPurgeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/adamsarsplus_coo49/AapDisruptionPurgeMixin.java), [`AapPurgeTailMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/adamsarsplus_coo49/AapPurgeTailMixin.java)

**Adam's Ars Plus: Disruption strips every beneficial effect cleanly.**

**Gameplay fix** (off by default): Disruption removes the victim's beneficial effects by index from inside the game's own loop over that victim's effects. Removing by index from a list that shrinks skips about every other beneficial effect, and changing the effects in the middle of that loop ends the loop with an error the game swallows, so the victim's other effects do not count down that tick. With this on, Disruption only marks the victim, and right after the effect loop every beneficial effect is removed through the game's normal removal (the same removal events as before), so visibility and the effect particles follow in the same tick. On the client it does nothing: the server's removals arrive as before. None of Adam's Ars Plus' code is copied.

**Idea:** Collections Of Optimizations (adamsarsplus.leanDisruptionPurge), idea text only

With Collections Of Optimizations: COO's adamsarsplus.leanDisruptionPurge makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes and the game's effect tick: 1,500 victims with 3,512 beneficial effects: after one effect tick every beneficial effect is gone (a listener that cancels a removal keeps its effect), every other effect counted down once, visibility and particle colour updated in the same tick; the original on twin victims kept 1,079 beneficial effects in 755 victims and lost the tick of 2,489 other effects in 1,028 victims; client victims left alone (11,837 checks, 0 failures).

**Ships switched off.** Set the key to `true` to use it.

---

### adamsarsplus_flame_aura_interval

**Since:** 1.0.49 · **Target:** Adam's Ars Plus 1.20.1-5.0.3 · **Side:** BOTH · **Kind:** change

**Mixin:** [`AapFlameIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/adamsarsplus_coo49/AapFlameIntervalMixin.java)

**Adam's Ars Plus: the Flame Deity aura looks around less often.** The Flame Deity aura asks the level for every living creature in a cube 36 blocks across around its holder on every tick, on the server and on the client, to hand out Marked For Cremation (80 ticks long, given again only when it has run out); the Ryan armour set renews the aura every tick while it is worn. The switch runs the search on one tick in the value's ticks, each holder on its own phase.

**Trade-off** (off by default): a creature that walks into the aura, or whose mark ran out, is marked up to the value minus one ticks later (half a second at 10). A value of 1 is the original.

**Value:** ticks between searches, default 10 (COO's default), range 1-80

**Idea:** Collections Of Optimizations (adamsarsplus.flameAuraScanInterval), idea text only

With Collections Of Optimizations: COO's adamsarsplus.flameAuraScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real effect class with 16 moving creatures and their own effect ticks: 600 holder ticks, searches 600 -> 60, 91.5 % of the creature ticks inside the aura marked (100 % before), the longest wait 9 ticks, the same mark (14,115 checks, 0 failures; at 2: 98.8 %, longest wait 1 tick, 10,220 checks, 0 failures); one holder tick with 40 creatures around 218.2 ns and 344 B -> 23.5 ns and 34 B (Core Ultra 9 285K; 15 rounds, interleaved, median; the harness answers the search from a list, the level's own search costs more).

**Ships switched off.** Set the key to `true` to use it.

---

### adamsarsplus_flame_aura_server_only

**Since:** 1.0.49 · **Target:** Adam's Ars Plus 1.20.1-5.0.3 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`AapFlameServerOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/adamsarsplus_coo49/AapFlameServerOnlyMixin.java)

**Adam's Ars Plus: the Flame Deity aura search runs on the server only.** The Flame Deity aura's search for creatures to mark also runs on the holder's own client every tick, where it hands out client-only Marked For Cremation effects (the server owns and applies the real ones).

**Trade-off** (off by default): the client no longer marks creatures around its own holder. Adam's Ars Plus uses the mark to let fire burn fire-immune creatures, so on the holder's screen those creatures burn without visible flames; damage and everything on the server are unchanged.

**Idea:** Collections Of Optimizations (adamsarsplus.skipClientFlameAura), idea text only

With Collections Of Optimizations: COO's adamsarsplus.skipClientFlameAura makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real effect class: with the switch on a client holder's tick searches nothing and marks nothing (40 of 40), a server holder's tick searches as before (40 of 40); off, the client tick marks the creatures around it (40 of 40).

**Ships switched off.** Set the key to `true` to use it.
