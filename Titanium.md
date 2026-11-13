# Titanium

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Titanium 3.8.35** (mod id `titanium`): Titanium machines, Industrial Foregoing's among them, get their recipe lists copied from a kept list instead of rebuilt by reflection on every call, read their block state once per facing question instead of two or three times, and no longer scan the inventory next to them for room when a sided push or pull starts from an empty slot. One is a trade-off that ships switched off: a progress bar written with the value it already holds no longer marks its machine changed, so such a write no longer notifies the machine's neighbours or runs Industrial Foregoing's recipe re-check. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`titanium_facing_single_state_read`](#titanium_facing_single_state_read) | Titanium 3.8.35 | BOTH | 1.0.49 | opt |
| [`titanium_progress_same_value_skip`](#titanium_progress_same_value_skip) | Titanium 3.8.35 | SERVER | 1.0.49 | change |
| [`titanium_recipe_list_snapshot`](#titanium_recipe_list_snapshot) | Titanium 3.8.35 | BOTH | 1.0.49 | opt |
| [`titanium_sided_transfer_empty_skip`](#titanium_sided_transfer_empty_skip) | Titanium 3.8.35 | SERVER | 1.0.49 | opt |

---

### titanium_facing_single_state_read

**Since:** 1.0.49 · **Target:** Titanium 3.8.35 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ActiveTileFacingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/titanium_coo49/ActiveTileFacingMixin.java)

**Titanium: a machine reads its block state once per facing question.** Every item and fluid capability question to a Titanium machine (each pipe, hopper or machine next to it asks, also on Industrial Foregoing machines) works out which way the machine faces, and Titanium asks the world for the machine's block state two or three times for that one answer. The switch reads the state once and asks the same questions of it in the same order; nothing can change the block between those reads, so the answer is the same.

**Idea:** Collections Of Optimizations (titanium.cachedFacingState), idea text only

With Collections Of Optimizations: COO's titanium.cachedFacingState makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Titanium's own machine class (Ryzen 9 3900X): 294 block states (vanilla blocks and blocks on Titanium's facing properties) gave the same facing, with 294 state reads instead of 600; against Titanium's class as it ships (stock) one facing question 32.4 -> 19.5 ns (horizontal machine), 23.8 -> 17.7 ns (all-facing machine).

---

### titanium_progress_same_value_skip

**Since:** 1.0.49 · **Target:** Titanium 3.8.35 · **Side:** SERVER · **Kind:** change

**Mixin:** [`ProgressBarSameValueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/titanium_coo49/ProgressBarSameValueMixin.java)

**Titanium: a progress bar written with the value it holds no longer marks its machine changed.** Titanium machines write their progress bar every tick, idle ones the same value (usually 0), and every write marks the machine changed: its chunk is flagged for saving, the comparators next to it are updated, and Industrial Foregoing's Resourceful Furnace and Dissolution Chamber look their recipes up again each time. With the switch a write of the value the bar already holds returns at once; the progress, the bar and the screen numbers stay the same.

**Trade-off** (off by default): a same-value progress write no longer notifies the machine's neighbours or re-runs the machine's own changed check (Industrial Foregoing's recipe re-check); filling or emptying the machine still does both as before.

**Idea:** Collections Of Optimizations (titanium.skipRedundantProgressWrite), idea text only

With Collections Of Optimizations: COO's titanium.skipRedundantProgressWrite makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Titanium's own progress bar (Ryzen 9 3900X): 400 random scripts of writes and bar ticks gave the same progress after every step, and of 20,000 writes the machine was notified for exactly the 4,856 that changed the value; a same-value write on a Titanium machine 54.3 -> 6.4 ns and 248 -> 24 bytes (the vanilla changed work only, Industrial Foregoing's recipe re-checks come on top).

**Ships switched off.** Set the key to `true` to use it.

---

### titanium_recipe_list_snapshot

**Since:** 1.0.49 · **Target:** Titanium 3.8.35 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`RecipeUtilSnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/titanium_coo49/RecipeUtilSnapshotMixin.java)

**Titanium: recipe lists are copied from a kept list instead of rebuilt by reflection.** Titanium hands its machines (Industrial Foregoing's Stonework Factory every tick, the Resourceful Furnace three times per change, the Dissolution Chamber, the Fluid Extractor and the laser drills) a fresh list of every recipe of a type: it finds the recipe table by reflection on every call and copies every recipe into the list with a stream. The switch reads the table directly and, while the type's recipe map is the same unchangeable map the server's recipe load built, copies a kept list of it: every caller still gets its own list with the same recipes in the same order. A reload gives a new kept list; other maps (the client's recipe sync) are copied as before.

**Idea:** Collections Of Optimizations (titanium.memoRecipeLists), idea text only

With Collections Of Optimizations: COO's titanium.memoRecipeLists makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Titanium's own recipe helper (Ryzen 9 3900X): 12,000 calls over unchangeable, hash and linked maps, missing types, reloads, replaced maps and a recipe manager subclass gave the same recipes in the same order and a fresh list each time; against the helper as it ships (stock) 1,000 smelting recipes 7,497 -> 458 ns and 15,336 -> 4,016 bytes per call, 10 recipes 147 -> 22 ns; a client-synced map 10,182 -> 10,149 ns (the same copy).

---

### titanium_sided_transfer_empty_skip

**Since:** 1.0.49 · **Target:** Titanium 3.8.35 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`SidedTransferEmptyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/titanium_coo49/SidedTransferEmptyMixin.java)

**Titanium: a sided push or pull from an empty slot no longer scans the destination inventory.** A Titanium machine's sided inventory pushing or pulling items first looks at the slot it takes from, then scans every slot of the inventory next to it for room, and only then notices that the slot it took from was empty and throws the scan away. The switch leaves that scan out when the slot is empty. The scan only asks the other inventory questions, which change nothing, with one exception that keeps the scan: a chest, barrel, shulker box or other container that still has its loot to roll rolls it the first time it is read, so next to such a container the scan runs as the mod ships it (1.0.49 to 1.0.49.2 left it out there too, and the loot stayed unrolled until the first real item or the first player). The moved items, the slots and every insert and extract are the same.

**Idea:** Collections Of Optimizations (titanium.skipEmptyTransferScan), idea text only

With Collections Of Optimizations: COO's titanium.skipEmptyTransferScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Titanium's own sided inventory (Ryzen 9 3900X): 24,000 random pushes and pulls (filters, slot limits, 1 to 54 destination slots) gave the same results, slots and inserts and extracts; against the class as it ships (stock) a transfer from empty slots into a full 54-slot inventory 126.8 -> 26.3 ns, into one with free slots 25.9 -> 25.4 ns; a transfer that moves an item 47.1 -> 47.1 ns (the same work).
