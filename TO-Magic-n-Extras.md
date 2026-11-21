# T.O Magic 'n Extras

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **T.O Magic 'n Extras 6.3.0** (mod id `traveloptics`), both trade-offs that ship switched off: its Blackout and Casting effects are looked up only on Iron's Spells' spell-casting mobs, the only ones it acts on, and the curio walk for its Sigil of the Spider Sorcerer is left out for entities without Spider Aspect. The same casts are cancelled and the same entities climb; each switch saves time on most entities and costs a little more on some others. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`traveloptics_caster_effect_precheck`](#traveloptics_caster_effect_precheck) | T.O Magic 'n Extras 6.3.0 | BOTH | 1.0.49 | change |
| [`traveloptics_climb_curio_effect_first`](#traveloptics_climb_curio_effect_first) | T.O Magic 'n Extras 6.3.0 | BOTH | 1.0.49 | change |

---

### traveloptics_caster_effect_precheck

**Since:** 1.0.49 · **Target:** T.O Magic 'n Extras 6.3.0 · **Side:** BOTH · **Kind:** change

**Mixins:** [`ToBlackoutCastPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/traveloptics_coo49/ToBlackoutCastPrecheckMixin.java), [`ToCastingCastPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/traveloptics_coo49/ToCastingCastPrecheckMixin.java)

**T.O Magic 'n Extras: Blackout and Casting effect checks only for spell-casting mobs.** T.O Magic 'n Extras looks up its Blackout and Casting effects on every living entity on every tick, on both sides, but acts only on Iron's Spells' spell-casting mobs (it cancels their cast). For every other entity the two effect lookups are now left out; spell-casting mobs are checked as before, so the same casts are cancelled.

**Trade-off** (off by default): against T.O Magic 'n Extras as shipped it saves time on most creatures, per tick 10.7 -> 7.7 ns without effects and 12.6 -> 7.6 ns with one other effect, but the spell-casting mobs it checks as before cost a little more: 11.2 -> 11.7 ns, and 14.5 -> 15.1 ns with the effects.

**Idea:** Collections Of Optimizations (traveloptics.leanCastEffectChecks), idea text only

With Collections Of Optimizations: COO's traveloptics.leanCastEffectChecks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on T.O Magic 'n Extras 6.3.0: 3,000 entities through both handlers: the same 749 casts cancelled, the effects looked up only for the 1,009 spell-casting mobs; the times above are medians of four fresh runs against the mod's own handlers, which measured against themselves stayed within 1.00 to 1.01 (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.

---

### traveloptics_climb_curio_effect_first

**Since:** 1.0.49 · **Target:** T.O Magic 'n Extras 6.3.0 · **Side:** BOTH · **Kind:** change

**Mixin:** [`ToClimbCurioPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/traveloptics_coo49/ToClimbCurioPrecheckMixin.java)

**T.O Magic 'n Extras: no curio walk for the spider sigil without Spider Aspect.** Every tick, for every living entity with Curios slots (players and mobs), T.O Magic 'n Extras walks every curio slot looking for its Sigil of the Spider Sorcerer and only then checks for Spider Aspect; climbing needs both. Without Spider Aspect the walk is now left out when Bons and Furious' shared Curios check vouches that the walk would only read; with Spider Aspect, or an inventory that check cannot vouch for, everything runs as before.

**Trade-off** (off by default): against T.O Magic 'n Extras as shipped it saves most of the walk for players with curio slots (325 -> 42 ns per player with 10 slot types), but every creature without curio slots, which the mod passes over cheaply, costs a little more (6.05 -> 6.21 ns per tick), and so does a player with Spider Aspect (301 -> 310 ns).

**Idea:** Collections Of Optimizations (traveloptics.leanClimbCurioScan), idea text only

With Collections Of Optimizations: COO's traveloptics.leanClimbCurioScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on T.O Magic 'n Extras 6.3.0 with Curios 5.14.1: 3,000 twin entities: identical motion, fall distance, slots and pending updates (133 climbed), the walk left out exactly for the 1,033 quiet inventories without Spider Aspect; the times above are medians of four fresh runs against the mod's own handler, which measured against itself stayed within 0.99 to 1.01 (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.
