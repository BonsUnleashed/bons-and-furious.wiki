# Modular Routers

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Modular Routers 12.1.1+mc1.20.1** (mod id `modularrouters`), all server-side: item modules (sender, puller, distributor) hand back the target inventory handler they remembered without looking their target's world up first. One is a gameplay fix that ships switched off: a vacuum module with a regulator augment no longer duplicates items on the ground once the router's buffer holds more than the regulator amount. One is a trade-off that ships switched off: a router that never ran an extruder module reads its six redstone sides without six look-ups in its extra data, about twice as fast, while a router that has run one answers a few nanoseconds slower. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`modularrouters_cached_handler_first`](#modularrouters_cached_handler_first) | Modular Routers 12.1.1+mc1.20.1 | SERVER | 1.0.49 | opt |
| [`modularrouters_extruder_side_fast_path`](#modularrouters_extruder_side_fast_path) | Modular Routers 12.1.1+mc1.20.1 | SERVER | 1.0.49 | change |
| [`modularrouters_vacuum_negative_split_fix`](#modularrouters_vacuum_negative_split_fix) | Modular Routers 12.1.1+mc1.20.1 | SERVER | 1.0.49 | change |

---

### modularrouters_cached_handler_first

**Since:** 1.0.49 · **Target:** Modular Routers 12.1.1+mc1.20.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`ModuleTargetHandlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modularrouters_coo49/ModuleTargetHandlerMixin.java)

**Modular Routers: a module's remembered target inventory is used before its world is looked up.** Every run of an item module (sender, puller, distributor) asks its target for the inventory handler; Modular Routers first looks the target's world up on the server and then hands back the handler it remembered, which does not need the world. With the switch the remembered handler comes back without the world lookup: the same handler object, and the lookup still runs whenever nothing is remembered.

**Idea:** Collections Of Optimizations (modularrouters.cacheTargetHandlerLookup), idea text only

With Collections Of Optimizations: COO's modularrouters.cacheTargetHandlerLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Modular Routers' own classes against the unchanged jar: 600 random worlds, 17,787 calls, the same handler object and the same block entity and capability look-ups every time, the world lookup left out exactly when a handler was remembered; a remembered handler 6.2 -> 4.8 ns per call (Ryzen 9 3900X, three fresh JVMs, stock 1.29x).

---

### modularrouters_extruder_side_fast_path

**Since:** 1.0.49 · **Target:** Modular Routers 12.1.1+mc1.20.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`RouterRedstoneMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modularrouters_coo49/RouterRedstoneMixin.java)

**Modular Routers: a router without extruder data reads its six redstone sides without six key look-ups.** On every neighbour change a router adds up the redstone power on its six sides, and before each side it builds the text "ExtruderDist" plus the side and looks it up in its extra data, to skip sides an extruder module has pushed blocks out of. A router that never ran an extruder has no such data, so all six look-ups answer nothing. With the switch such a router reads the same six sides in the same order without the look-ups; a router with extra data runs its own code.

**Trade-off** (off by default): nothing in the game changes, but a router that holds extra data (one that has run an extruder module) answers its redstone check a few nanoseconds slower (191 -> 199 ns), while every other router answers about twice as fast (136 -> 65 ns).

**Idea:** Collections Of Optimizations (modularrouters.fastExtruderSideCheck), idea text only

With Collections Of Optimizations: COO's modularrouters.fastExtruderSideCheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Modular Routers' own router against the unchanged jar: 20,000 routers (extra data missing, empty, with extruder distances of several values and types, other keys only; random signals incl. 15; no level): the same answer or exception, the same redstone reads in the same order and the same extra data afterwards; no extra data 136 -> 65 ns and 496 -> 144 bytes per check (three fresh JVMs), with other extra data 191 -> 199 ns (eight fresh JVMs) (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.

---

### modularrouters_vacuum_negative_split_fix

**Since:** 1.0.49 · **Target:** Modular Routers 12.1.1+mc1.20.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`VacuumClampMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modularrouters_coo49/VacuumClampMixin.java)

**Modular Routers: a vacuum module with a regulator no longer multiplies items on the ground.** A vacuum module with a regulator augment works out how much room is left as the regulator amount minus what the router's buffer already holds. Once the buffer holds more than that amount (the amount was lowered, or another module filled the buffer) the room is negative, and splitting a negative count off an item on the ground makes that item grow while nothing is inserted: every run of the module duplicates items. With the switch a negative room takes nothing; every other vacuum run is unchanged.

**Gameplay fix** (off by default): a vacuum module whose buffer already holds more than its regulator amount stops duplicating the items it touches on the ground; the check costs about 2 ns per vacuumed item.

**Idea:** Collections Of Optimizations (modularrouters.clampVacuumRegulator), idea text only

With Collections Of Optimizations: COO's modularrouters.clampVacuumRegulator makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Modular Routers' own vacuum module against the unchanged jar: 6,000 random runs; unchanged, 878 of them duplicated 22,535 items on the ground, with the switch none did, nothing was taken or inserted there, and the other 5,122 runs were identical (return value, buffer, every ground stack, removals, particles); a run with no room left 72.97 -> 75.06 ns (Ryzen 9 3900X, eight fresh JVMs).

**Ships switched off.** Set the key to `true` to use it.
