# Powah

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Powah 5.0.11** (mod id `powah`): an Energy Hopper charges the items of the container in front of it without first copying every slot into a stream and a new list, and Powah's energy items no longer rewrite their energy tag when the value did not change; offers, totals and item data stay the same. Three are trade-offs that ship switched off: an empty Energy Hopper leaves its container alone and any hopper marks its container changed only when it charged something, an empty Player Transmitter or Battery leaves the player's inventory alone (the Forge event that lets other mods add items is then not posted), and a Powah block with no energy to give no longer offers its neighbours nothing. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`powah_container_charge_idle_skip`](#powah_container_charge_idle_skip) | Powah 5.0.11 | SERVER | 1.0.49 | change |
| [`powah_container_charge_streamless`](#powah_container_charge_streamless) | Powah 5.0.11 | SERVER | 1.0.49 | opt |
| [`powah_idle_player_charge_skip`](#powah_idle_player_charge_skip) | Powah 5.0.11 | SERVER | 1.0.49 | change |
| [`powah_item_energy_same_value_write_skip`](#powah_item_energy_same_value_write_skip) | Powah 5.0.11 | BOTH | 1.0.49 | opt |
| [`powah_zero_energy_push_skip`](#powah_zero_energy_push_skip) | Powah 5.0.11 | SERVER | 1.0.49 | change |

---

### powah_container_charge_streamless

**Since:** 1.0.49 · **Target:** Powah 5.0.11 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`PowahContainerChargeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/powah_coo49/PowahContainerChargeMixin.java)

**Powah: an Energy Hopper charges the container in front of it without copying its slots into a list first.** Every tick an Energy Hopper asks Powah to charge the items in the container it points at, and Powah answers by building a numbered range, a stream and a new list of every slot of that container (54 entries for a double chest) before it looks at a single item. The switch reads the same slots in the same order into a plain array and then offers each energy item exactly what Powah would have offered, in the same order, with the same end notification and the same total.

**Idea:** Collections Of Optimizations (powah.leanContainerCharge), idea text only

With Collections Of Optimizations: COO's powah.leanContainerCharge makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Powah 5.0.11's own handler (Ryzen 9 3900X): 6,000 random containers (empty, plain and energy items that take all, nothing, too much or answer an offer of nothing, a broken slot), random charge budgets incl. 0 and negative: every slot read, capability question, offer, end notification, total and error the same as Powah's (218,185 checks with the other Powah switches, 0 failures). Per hopper tick, stock -> switch: a 27-slot chest with 4 energy items 132.1 -> 58.9 ns and 352 -> 128 bytes, a chest of plain stacks 165.6 -> 87.2 ns, an empty chest 109.9 -> 46.5 ns, a 3-slot furnace 63.0 -> 15.2 ns, a full double chest 280.5 -> 187.9 ns; no measured path slower (lowest 1.5x).

---

### powah_container_charge_idle_skip

**Since:** 1.0.49 · **Target:** Powah 5.0.11 · **Side:** SERVER · **Kind:** change

**Mixin:** [`PowahContainerIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/powah_coo49/PowahContainerIdleMixin.java)

**Powah: an empty Energy Hopper leaves its container alone, and marks it changed only when it charged something.** An Energy Hopper with no energy (or a charge rate of 0) still walks every slot of the container in front of it on every tick, offers every energy item nothing, and then tells the container it changed, so a chest in front of an empty hopper is marked for saving and its comparator neighbours are updated twenty times a second, forever. With the switch on such a hopper does nothing at all, and a hopper that does have energy marks the container changed only when energy actually went into an item. The items offered energy, their order and the amounts are the same as before.

**Trade-off** (off by default): items whose own code reacts to being offered nothing (Powah's own batteries rewrite their energy tag) are not touched while the hopper is empty, and a container is no longer marked changed (no comparator update, no extra chunk save) on ticks where nothing was charged.

**Idea:** Collections Of Optimizations (powah.leanContainerCharge), idea text only

With Collections Of Optimizations: COO's powah.leanContainerCharge makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Powah 5.0.11's own handler (Ryzen 9 3900X): 6,000 random containers: with energy every call the same as Powah's except the end notification when nothing was charged; with none, no slot read and 0. A 27-slot chest in front of an empty hopper, stock -> switch: 164.8 ns and 352 bytes -> 4.8 ns and 0 bytes per hopper tick; charging 156.5 -> 66.6 ns.

**Ships switched off.** Set the key to `true` to use it.

---

### powah_idle_player_charge_skip

**Since:** 1.0.49 · **Target:** Powah 5.0.11 · **Side:** SERVER · **Kind:** change

**Mixin:** [`PowahPlayerChargeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/powah_coo49/PowahPlayerChargeMixin.java)

**Powah: an empty Player Transmitter or Battery leaves the player's inventory alone.** A Player Transmitter with a bound player in reach, and every Battery in a player's inventory, tries to charge that player's items on every tick: Powah copies the main inventory, armour and offhand into three lists, posts a Forge event so other mods can add items, filters the pile and offers every energy item a share. When the transmitter or battery is empty, or its rate is 0, every one of those offers is 0. With the switch on that case answers 0 before any of it happens; a transmitter or battery that holds energy behaves exactly as before.

**Trade-off** (off by default): while a transmitter or battery is empty, the Forge event that lets other mods add items to the charge list is not posted (their listeners do not run), and the player's items are not offered nothing (Powah's own items would rewrite their energy tag).

**Idea:** Collections Of Optimizations (powah.skipIdlePlayerCharge), idea text only

With Collections Of Optimizations: COO's powah.skipIdlePlayerCharge makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Powah 5.0.11's own handler (Ryzen 9 3900X): 1,500 random inventories and budgets: the same offers, event posts and answers whenever there is energy to give; with none, 0 at once. Per tick, stock -> switch, 12 stacks and 2 energy items: an empty transmitter 1,200 ns and 1,624 bytes -> 0.3 ns and 0 bytes; a charging one 1,207 -> 1,134 ns.

**Ships switched off.** Set the key to `true` to use it.

---

### powah_zero_energy_push_skip

**Since:** 1.0.49 · **Target:** Powah 5.0.11 · **Side:** SERVER · **Kind:** change

**Mixin:** [`PowahEnergyPushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/powah_coo49/PowahEnergyPushMixin.java)

**Powah: a machine with no energy to give no longer offers its neighbours nothing.** Every Powah block that holds energy (cells, solar panels, generators, ender cells, dischargers, hoppers, the reactor) ends its tick by offering energy out of each of its faces. A panel at night, a generator without fuel or an empty cell offers 0, and Powah still looks up the block entity next to each face, asks it for its energy capability and hands it 0. With the switch on an offer of 0 is answered with 0 at once; any offer above 0 runs as before.

**Trade-off** (off by default): neighbours are no longer handed an offer of 0 energy (Forge's energy rules say that moves nothing, but a mod that counts every offer, for example for an input statistic, sees fewer of them), and a missing neighbour block entity is no longer created by that look-up.

**Idea:** Collections Of Optimizations (powah.skipIdleEnergyPush), idea text only

With Collections Of Optimizations: COO's powah.skipIdleEnergyPush makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Powah 5.0.11's own handler (Ryzen 9 3900X): 3,000 random pushes: the same look-ups, offers and answers for every offer above 0; for 0 or less, 0 with no look-up. Per face, stock -> switch: offering 0, 9.6 -> 0.3 ns; offering 100, 9.6 -> 11.0 ns (the check costs about 1.5 ns on every offer above 0). A 100-panel solar farm at night: 600 face pushes per tick.

**Ships switched off.** Set the key to `true` to use it.

---

### powah_item_energy_same_value_write_skip

**Since:** 1.0.49 · **Target:** Powah 5.0.11 · **Side:** BOTH (where items are charged, in practice the server) · **Kind:** opt

**Mixin:** [`PowahItemEnergyWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/powah_coo49/PowahItemEnergyWriteMixin.java)

**Powah: a battery or other Powah energy item no longer rewrites its energy tag with the value it already holds.** Powah keeps the charge of its energy items in the item's own data and writes it back after every charge, drain or use, also when nothing moved (a full battery in a charger, an empty one in a discharger), building the tag key anew each time. With the switch Powah still finds or creates the item's energy data itself; a value that did not change is then left as it is, and a value that did change is written with the same key, type and number. The item data, its saved bytes and whether items stack are exactly as before.

**Idea:** Collections Of Optimizations (powah.skipNoopItemEnergyWrites), idea text only

**Measured:** offline on Powah 5.0.11's own item energy (Ryzen 9 3900X): 2,500 items with every tag state and 38,950 random charges, drains, uses and direct sets: the same answers, stored energy, item data and saved bytes after every call. Per call, stock -> switch: a full battery offered energy 56.3 -> 32.6 ns and 96 -> 0 bytes; a battery charged and drained in turn 170.9 -> 107.1 ns and 288 -> 48 bytes per pair; an item whose data has to be set up first 61.6 -> 44.8 ns; no measured path slower (lowest 1.4x).
