# Mob Grinding Utils

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Mob Grinding Utils 1.20.1-1.1.0** (mod id `mob_grinding_utils`): the Ender Inhibitor check made for every teleport on the server (endermen dodging, chorus fruit, shulkers) skips the chunk sections that cannot hold an active inhibitor, with the same answer and the same chunk lookups, and fans build and send their block entity data only when it changed instead of twenty times a second. The swelling body drawn over chickens fed with chicken feed is built once instead of on every frame, and the chicken fuse checks no longer give every chicken an empty Forge data tag that it keeps and saves. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mobgrindingutils_chicken_swell_model_reuse`](#mobgrindingutils_chicken_swell_model_reuse) | Mob Grinding Utils 1.20.1-1.1.0 | CLIENT | 1.0.49 | opt |
| [`mobgrindingutils_chicken_tag_peek`](#mobgrindingutils_chicken_tag_peek) | Mob Grinding Utils 1.1.0 | BOTH | 1.0.49 | opt |
| [`mobgrindingutils_fan_sync_dedup`](#mobgrindingutils_fan_sync_dedup) | Mob Grinding Utils 1.20.1-1.1.0 | SERVER | 1.0.49 | opt |
| [`mobgrindingutils_inhibitor_scan_sections`](#mobgrindingutils_inhibitor_scan_sections) | Mob Grinding Utils 1.20.1-1.1.0 | SERVER | 1.0.49 | opt |

---

### mobgrindingutils_inhibitor_scan_sections

**Since:** 1.0.49 · **Target:** Mob Grinding Utils 1.20.1-1.1.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`InhibitorScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mobgrindingutils_coo49/InhibitorScanMixin.java)

**Mob Grinding Utils: the Ender Inhibitor check skips chunk sections without an inhibitor.** Mob Grinding Utils checks every teleport on the server (endermen dodging, chorus fruit, shulkers; a failed attempt checks again, up to 64 times in one tick) for an active Ender Inhibitor near the entity, reading every block of the entity's box grown by 8 blocks: about 5,200 block reads for an enderman. The switch walks the same blocks in the same order with the same chunk lookups (a lookup that only repeats the one just made is left out, it can only return the same chunk), but skips the blocks of chunk sections whose block palette cannot hold an active inhibitor. The answer, and every chunk the check loads or touches, are the same.

**Idea:** Collections Of Optimizations (mobgrindingutils.fastEnderInhibitorScan), idea text only

With Collections Of Optimizations: COO's mobgrindingutils.fastEnderInhibitorScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mob Grinding Utils 1.20.1-1.1.0 (Ryzen 9 3900X): 6,000 random checks in 40 random worlds (every palette kind, inhibitors on and off, overwritten ones, boxes across chunk and section borders and near the build limits): the same answers and the same chunk lookups in the same order (12,309 checks, 0 failures). An enderman's check without an inhibitor nearby 70.1 -> 6.1 microseconds, with one in the far corner of its box 66.7 -> 9.7.

---

### mobgrindingutils_fan_sync_dedup

**Since:** 1.0.49 · **Target:** Mob Grinding Utils 1.20.1-1.1.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`FanSyncDedupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mobgrindingutils_coo49/FanSyncDedupMixin.java)

**Mob Grinding Utils: fans send their state only when it changed.** Every fan announces a block update on every server tick, which makes the server build the fan's whole block entity data (its upgrades and blow area) twice and send it to every player near it, twenty times a second, even when nothing changed. With the switch a fan keeps the values its last packet was made of (upgrades, blow distances, the area box toggle) and compares them on each tick: while they are unchanged and nothing different was handed out since (a player who starts watching the fan in between gets the next packet, as before), nothing is built and no packet is sent; otherwise the packet goes out as before, built once. Once a second an unchanged fan sends its state anyway, and a request that does not come from the every-tick update is always answered: a client that lost its copy of the fan (it broke the fan, the server refused, and the block came back blank on that client) has it again within a second (1.0.49 to 1.0.49.2 sent nothing until the fan next changed). Fans that carry Forge data or capability data from other mods are left to the mod's own code. Every player sees the same fan. Exact variant: packets identical to the previous one are sent once a second instead of twenty times, so a client keeps its fan's objects instead of rebuilding them from the same data every tick.

**Idea:** Collections Of Optimizations (mobgrindingutils.leanFanBroadcast), idea text only

With Collections Of Optimizations: COO's mobgrindingutils.leanFanBroadcast makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mob Grinding Utils 1.20.1-1.1.0 (Ryzen 9 3900X): 200 random 400-tick scripts (fan changes, upgrades changed in place, changes undone within a tick, players joining and leaving, Forge data and changing capability data added midway): every player held the original's fan state after every broadcast (3,140,765 checks, 0 failures); 80,000 -> 23,763 packets (measured before the once-a-second repeat was added: with it, at most one more packet per fan and second). Server thread per fan and tick with one player: unchanged 414 -> 24 ns, changed on every tick 427 -> 333 ns; network threads 1.2 microseconds -> none per player while unchanged; each client 0.2 to 0.4 microseconds less per packet left out.

---

### mobgrindingutils_chicken_swell_model_reuse

**Since:** 1.0.49 · **Target:** Mob Grinding Utils 1.20.1-1.1.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ChickenSwellModelMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mobgrindingutils_coo49/ChickenSwellModelMixin.java)

**Mob Grinding Utils: the swelling chicken body is built once.** Mob Grinding Utils draws a swelling body over every chicken fed with chicken feed and builds that body model from scratch for every such chicken on every frame (mesh, baked parts, model and texture name). The switch builds it once and reuses it. Nothing ever moves a part of that model, so exactly the same vertices are drawn.

**Idea:** Collections Of Optimizations (mobgrindingutils.cacheChickenSwellModel), idea text only

With Collections Of Optimizations: COO's mobgrindingutils.cacheChickenSwellModel makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mob Grinding Utils 1.20.1-1.1.0 (Ryzen 9 3900X): 3,000 frames with random swell counters, body rotations, light values and poses drew the same render calls with the same values; one fed chicken's overlay per frame 1,947 -> 1,258 ns and 10,952 -> 7,472 bytes (into a recording buffer).

---

### mobgrindingutils_chicken_tag_peek

**Since:** 1.0.49 · **Target:** Mob Grinding Utils 1.1.0 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PpChickenEntityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/persistentpeek_coo49/PpChickenEntityMixin.java), [`PpChickenFuseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/persistentpeek_coo49/PpChickenFuseMixin.java), [`PpChickenSwellMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/persistentpeek_coo49/PpChickenSwellMixin.java)

**Mob Grinding Utils: the chicken fuse checks no longer create empty chicken data.** On every tick of every chicken, and on the client every time one is drawn, Mob Grinding Utils asks the chicken's Forge data whether it is about to explode. Asking creates that data the first time, so every chicken gets an empty Forge data tag that it keeps in memory and saves with itself. With the switch that first question reads the chicken's data when it exists and otherwise answers from a shared empty tag that nothing writes; every later read or write still uses the real data, and a class with its own data method is still asked through that method. Exact variant: chickens that nothing stores Forge data on no longer carry and save an empty ForgeData tag.

**Idea:** Collections Of Optimizations (mobgrindingutils.leanChickenTag), idea text only

With Collections Of Optimizations: COO's mobgrindingutils.leanChickenTag makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mob Grinding Utils' own fuse and swell checks with Industrial Foregoing's filter (Ryzen 9 3900X): the same 24,000 twin cases on each side gave the same answers and data as Mob Grinding Utils' own classes; against them the fuse check 5.84 -> 5.34, 5.83 -> 5.40 and 5.75 -> 5.35 ns, the swell check 5.47 -> 1.69, 4.12 -> 1.73 and 5.68 -> 1.77 ns in three separate runs each (16 interleaved rounds, median; two identical arms 0.999 / 1.001 and 1.069 / 1.002), the first check 65.9 -> 1.9 bytes.
