# GTBC's Geomancy Plus

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **GTBC's Geomancy Plus 2.0.0** (mod id `gtbcs_geomancy_plus`): the search for another Geomancy Grandmaster within 64 blocks, made before a grandmaster spawns on its own, skips its walk over the entities while the world holds no grandmaster. One is a trade-off that ships switched off: the casting tick asks only spell casting mobs for its Casting effect, which changes nothing in the game but costs more than it saves on most entities, so it only pays where most creatures carry effects. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`gtbcs_geomancy_caster_effect_precheck`](#gtbcs_geomancy_caster_effect_precheck) | GTBC's Geomancy Plus 2.0.0 | BOTH | 1.0.49 | change |
| [`gtbcs_geomancy_grandmaster_spawn_presence_gate`](#gtbcs_geomancy_grandmaster_spawn_presence_gate) | GTBC's Geomancy Plus 2.0.0 | SERVER | 1.0.49 | opt |

---

### gtbcs_geomancy_caster_effect_precheck

**Since:** 1.0.49 · **Target:** GTBC's Geomancy Plus 2.0.0 · **Side:** BOTH · **Kind:** change

**Mixin:** [`GeomancyCastingPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/gtbcsgeomancy_coo49/GeomancyCastingPrecheckMixin.java)

**GTBC's Geomancy Plus: the casting tick asks only spell casting mobs for its Casting effect.** Geomancy Plus looks at every living entity of the world on every tick, on both sides, for its Casting effect, and stops the spell of a spell casting mob that has it. Only Iron's Spellbooks spell casting mobs can be stopped, so for every other entity the effect lookup answers something the code never acts on. With the switch the lookup is left out for entities that are not spell casting mobs (they get "no effect", which leads to the same nothing); spell casting mobs are looked at as before. The game behaves exactly the same either way.

**Trade-off** (off by default): the lookup it leaves out is so cheap that the check around it costs more on most entities. Against Geomancy Plus as shipped, per entity tick: 8.8 -> 10.2 ns for a creature without effects and 9.5 -> 12.0 ns for a spell casting mob; only creatures with effects gain (11.3 -> 10.2 ns). Turn it on only where most creatures carry effects.

**Idea:** Collections Of Optimizations (gtbcsgeomancy.skipNonCasterCastingTick), idea text only

With Collections Of Optimizations: COO's gtbcsgeomancy.skipNonCasterCastingTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Ryzen 9 3900X): 8,000 random entities on both sides (spell casting mobs and others, with and without the effect, on server and client levels): the same stopped spells in both arms; the times above are medians of four fresh runs against the jar's own method, where that method measured against itself stayed within 0.96 to 1.03

**Ships switched off.** Set the key to `true` to use it.

---

### gtbcs_geomancy_grandmaster_spawn_presence_gate

**Since:** 1.0.49 · **Target:** GTBC's Geomancy Plus 2.0.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`GeomancyGrandmasterSpawnGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/gtbcsgeomancy_coo49/GeomancyGrandmasterSpawnGateMixin.java)

**GTBC's Geomancy Plus: the Geomancy Grandmaster's spawn rule skips its search while no grandmaster exists.** Before a Geomancy Grandmaster spawns on its own (not from a spawner), in daylight under the open sky, the game looks for another grandmaster within 64 blocks, searching a 129-block cube of entities each time. vanilla_entity_class_count_layer now counts grandmasters while Geomancy Plus is installed; while a world holds none, that search leaves out its walk over the entities (see vanilla_entity_walk_skip) and finds nothing, as it would have found nothing. With a grandmaster anywhere in that world the search runs in full.

**Idea:** Collections Of Optimizations (gtbcsgeomancy.gateGrandmasterSpawnScan), idea text only With Collections Of Optimizations 5.8: COO's grandmaster spawn gate (gtbcsgeomancy.gateGrandmasterSpawnScan) reads COO's own grandmaster count, which COO leaves out next to Bons and Furious, so on its own it would see no grandmaster anywhere and skip the spacing check on every spawn. Bons and Furious leaves that gate out whenever COO leaves its count out; this switch makes the same gate exactly. One log line says so.

With Collections Of Optimizations: COO's MixinGeomancyEntityTracking makes the same change; whenever COO's own mixin plugin applies it this switch steps aside, otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class and the game's own level (Ryzen 9 3900X): 700 random worlds with grandmasters added, moved and removed: 5,600 spawn checks gave the same answers, block reads and profiler counts. Per check with 300 pigs around, against Geomancy Plus as shipped (medians of four fresh runs): no grandmaster 2,317 -> 114 ns; with one 300 blocks away 2,277 and 2,310 ns (0.98), with one within 64 blocks 2,930 and 2,955 ns (0.99)
