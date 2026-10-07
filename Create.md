# Create

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 170-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Create 6.0.8** (mod id `create`), all added in 1.0.30: contraption collision boxes are built in one pass, and three changes make funnel extraction and contraption storage cheaper. Create itself shipped these ideas only for Minecraft 1.21.1; each section names its source. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`create_collision_single_pass`](#create_collision_single_pass) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`create_item_helper_empty_slots`](#create_item_helper_empty_slots) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`create_mounted_slot_index`](#create_mounted_slot_index) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`create_single_pass_extraction`](#create_single_pass_extraction) | Create 6.0.8 | BOTH | 1.0.30 | opt |

---

### create_collision_single_pass

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ContraptionCollisionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_contraptions/ContraptionCollisionMixin.java), [`VoxelShapeAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_contraptions/VoxelShapeAccessor.java)

**Create contraption collision boxes in one pass.** When a contraption or train is assembled, loaded or changes a block, Create builds its collision boxes in the background by joining every block's shape into one shape, block after block, and each join rebuilds everything joined so far: a few hundred blocks take tenths of a second and hundreds of megabytes of garbage. The switch collects the same block shapes and builds the combined shape's boxes in one pass: the same boxes in the same order, to the last bit. Where Minecraft's joining could round or merge nearly equal coordinates, or for shape types it does not know, Create's own joining runs instead.

**Idea:** Create issue #6902 and Create 6.0.9's changelog (1.21.1), backported by Create Optimized Trains; idea text only. This is not Create 6.0.10's later collision change.

**Measured:** a 200-block carriage 31.3 -> 0.22 ms and 13.2 -> 0.11 MB, a 400-block carriage 369 -> 1.3 ms and 108 -> 0.25 MB, 5,000 plain blocks 150 -> 1.5 ms; 10,349 shape lists and 600 real contraptions identical, also with Radium's shape code

---

### create_mounted_slot_index

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MountedSlotIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/MountedSlotIndexMixin.java)

**Create contraption storage slot lookup.** Every slot access on a contraption's or train's combined storage (Forge's CombinedInvWrapper inside Create's MountedItemStorageWrapper) first scans the list of mounted chests and vaults to find the one holding that slot. The switch answers from a table built once from the same fixed slot boundaries: the same storage for every slot number, including out-of-range ones; a wrapper class other than Create's two keeps the scan.

**Idea:** Create PR #9706 (1.21.1) and Create Repair, idea text only

**Measured:** slot reads through the wrapper 6.5 -> 5.7 ns (4 storages), 14.7 -> 6.4 ns (40), 26.7 -> 5.9 ns (120); 5.5 million slot answers on 3,000 real wrappers identical, incl. adversarial boundary arrays

---

### create_item_helper_empty_slots

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ItemHelperExtractMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/ItemHelperExtractMixin.java), [`SidedInvWrapperAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/SidedInvWrapperAccessor.java), [`CompoundContainerAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/CompoundContainerAccessor.java)

**Create extraction skips empty slots.** Create's item extraction loop (funnels, chutes, contraption funnels, deployers, the schematicannon) simulates an extraction from every slot of a chest, empty or not, and funnels and chutes repeat it every tick while nothing can be taken. For Forge's and Minecraft's own inventory classes, whose code was checked for this, an empty slot cannot give anything, so it is skipped before that call; every other inventory keeps Create's loop as it is.

**Idea:** Create PR #9706 (1.21.1) and Create Repair, idea text only

**Measured:** an idle poll of an empty chest 887 -> 576 ns, of a chest with 3 stacks 794 -> 296 ns; 60,000 extraction cases on 13 inventory kinds identical (results, contents, predicate and handler call logs)

---

### create_single_pass_extraction

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`InvManipulationExtractMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/InvManipulationExtractMixin.java), [`FilteringBehaviourAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/FilteringBehaviourAccessor.java)

**Create funnels extract in one pass.** When a funnel takes items out of an inventory, Create first runs the whole extraction simulated and then again for real. For funnels with no filter or a plain item filter on Forge's and Minecraft's own inventory classes, the simulated pass changes nothing, so the real pass alone gives the same items and leaves the same inventory. Since 1.0.34 it also works on its own: with create_item_helper_empty_slots switched off (or skipped), double chests and sided inventories (furnaces, brewing stands, shulker boxes) keep Create's own two passes instead of stopping the server.

**Idea:** Create PR #9706 (1.21.1) and Create Repair, idea text only

**Measured:** a funnel taking one item from a chest 257 -> 212 ns (item in the first slot), 724 -> 393 ns (last slot); 30,000 funnel extraction cases identical (results, contents, call logs)
