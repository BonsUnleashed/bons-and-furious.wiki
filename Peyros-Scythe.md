# Peyro's Scythe

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Peyro's Scythe 1.20.1-1.3.3** (mod id `peyroscythe`). Two are trade-offs that ship switched off: the Crimson Moon, the Golden Bell and the Mundus give their effects to the creatures inside them every few ticks instead of every tick, so a creature that steps in gets its effect a few ticks later and one that steps out loses it a few ticks earlier, and your game leaves the aura searches and effect hand-outs (the Frost Fog's too) to the server, so an aura's effect on you arrives about one network round trip later. The third is a gameplay fix that ships switched off: your game no longer runs Black Flame Wings' contact damage itself, which fired Iron's Spellbooks' spell damage event and Forge's attack event for hits that never land; the server's damage stays as it is. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`peyroscythe_aura_apply_interval`](#peyroscythe_aura_apply_interval) | Peyro's Scythes & Spells 1.20.1-1.3.3 | BOTH | 1.0.49 | change |
| [`peyroscythe_aura_server_only`](#peyroscythe_aura_server_only) | Peyro's Scythes & Spells 1.20.1-1.3.3 | CLIENT | 1.0.49 | change |
| [`peyroscythe_black_flame_wings_server_contact`](#peyroscythe_black_flame_wings_server_contact) | Peyro's Scythes & Spells 1.20.1-1.3.3 | CLIENT | 1.0.49 | change |

---

### peyroscythe_aura_apply_interval

**Since:** 1.0.49 · **Target:** Peyro's Scythes & Spells 1.20.1-1.3.3 · **Side:** BOTH · **Kind:** change

**Mixins:** [`PeyroCrimsonMoonIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroCrimsonMoonIntervalMixin.java), [`PeyroGoldenBellIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroGoldenBellIntervalMixin.java), [`PeyroMundusIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroMundusIntervalMixin.java)

**Peyro's Scythes & Spells: the Crimson Moon, the Golden Bell and the Mundus hand out their effects every few ticks.** These three spell auras give their effect (Moon Frenzy, Holy Bell Suppression, Viator Mundi) again to every creature inside them on every tick: each time a new effect, two events, the effect's attribute bonuses taken off and put back, and for the Crimson Moon a rewrite of the creature's moon frenzy marks. With the switch on they do it only every N ticks (the value), on the aura's own beat. Every effect lasts longer than N ticks, so a creature that stays inside keeps its effect without a gap.

**Trade-off** (off by default): a creature that steps into an aura gets the effect up to N - 1 ticks later, one that steps out loses it up to N - 1 ticks earlier, and one that only passes through between two beats does not get it; the Crimson Moon updates its moon frenzy marks only on beat ticks.

**Value:** ticks between the aura effect hand-outs, default 10 (COO's default), range 1-19

**Idea:** Collections Of Optimizations (peyroscythe.auraEffectApplyInterval), idea text only

With Collections Of Optimizations: COO's peyroscythe.auraEffectApplyInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: 600 random worlds with creatures walking in and out, at 10, 4 and 1: the hand-outs are exactly the shipped ones on beat ticks, the tracking and the sounds are unchanged, the effect is never there where the shipped code had none and is the same whenever a creature stayed inside for a full beat; at 1 everything is as shipped. Per aura tick with 20 creatures inside at 10: Crimson Moon 3,330 -> 3,065 ns, Golden Bell 3,560 -> 3,282 ns, Mundus 3,140 -> 2,634 ns (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.

---

### peyroscythe_aura_server_only

**Since:** 1.0.49 · **Target:** Peyro's Scythes & Spells 1.20.1-1.3.3 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`PeyroCrimsonMoonServerOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroCrimsonMoonServerOnlyMixin.java), [`PeyroGoldenBellServerOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroGoldenBellServerOnlyMixin.java), [`PeyroMundusServerOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroMundusServerOnlyMixin.java), [`PeyroFrostFogServerOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroFrostFogServerOnlyMixin.java)

**Peyro's Scythes & Spells: your game leaves the aura searches and effect hand-outs to the server.** The Crimson Moon, the Golden Bell and the Mundus search for the creatures in their box every few ticks and the Frost Fog searches its radius every tick, on your game as well as on the server, and then give your game's copies of those creatures the effects and the freezing too. With the switch on your game skips these searches and hand-outs; the server does all of it as before and sends you the results.

**Trade-off** (off by default): you get an aura's effect on yourself from the server, about one network round trip later than your game would have given it (the Golden Bell's slowdown of your own movement starts and ends that much later); other creatures no longer get effect copies that only your game has (the server does not send other creatures' effects, and your game never removed these copies), and their Frost Fog freezing comes from the server.

**Idea:** Collections Of Optimizations (peyroscythe.serverOnlyAuraScans), idea text only

With Collections Of Optimizations: COO's peyroscythe.serverOnlyAuraScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: 300 random worlds: on server levels both arms the same in every record (243,364 aura ticks, 345,433 hand-outs); on client levels with the switch no search (135,177 shipped), no hand-out (345,433 shipped), no marks and no freezing writes (28,358 shipped Frost Fog ticks with writes); the four auras' client tick with 20 creatures inside and 200 around 16,144 -> 12,274 ns (8,785 -> 7,268 bytes) (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.

---

### peyroscythe_black_flame_wings_server_contact

**Since:** 1.0.49 · **Target:** Peyro's Scythes & Spells 1.20.1-1.3.3 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`PeyroBlackFlameWingsContactMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/peyroscythe_coo49/PeyroBlackFlameWingsContactMixin.java)

**Peyro's Scythes & Spells: Black Flame Wings' contact damage is left to the server.**

**Gameplay fix** (off by default): while you have Black Flame Wings, its effect looks for the creatures touching you every 10 ticks and damages them, on the server and also on your own game, where the damage call fires Iron's Spellbooks' spell damage event and Forge's attack event for a hit that never lands, marks the creature as the one you last hurt and sets its invulnerability timer on your game's copy. With this on your game skips that contact part; the server's damage, the particles, the Angel Wings removal, the mana drain and the fall damage reset stay as they are. None of Peyro's Scythes & Spells' code is copied.

**Idea:** Collections Of Optimizations (peyroscythe.blackFlameWingsServerOnlyContact), idea text only

With Collections Of Optimizations: COO's peyroscythe.blackFlameWingsServerOnlyContact makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 400 random calls with 0 to 4 creatures touching: on server levels both arms the same (194 calls); on client levels the contact damage calls and invulnerability writes are gone (155 of 206 calls had them), everything else the same; per client call with 3 creatures touching 333 -> 215 ns (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.
