# Create

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **Create 6.0.8** (mod id `create`). Four were added in 1.0.30: contraption collision boxes are built in one pass, and three changes make funnel extraction and contraption storage cheaper. Create itself shipped those four ideas only for Minecraft 1.21.1; each section names its source. Since 1.0.49 Create block entities tick only the behaviours that do real work per tick (about half of Create's behaviour classes only count down an unused timer there), and on the client the line-of-sight search for blocks with big outlines, such as water wheels and large cogs, no longer reads the same blocks again at each step. Since 1.1.3 item names are checked for wood words before Create's recipe expressions run, so data packs load faster. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`create_big_outline_probe_dedupe`](#create_big_outline_probe_dedupe) | Create 6.0.8 | CLIENT | 1.0.49 | opt |
| [`create_collision_single_pass`](#create_collision_single_pass) | Create 6.0.8 | BOTH | 1.0.30 | opt |
| [`create_cutting_recipe_names`](#create_cutting_recipe_names) | Create 6.0.8 | BOTH | 1.1.3 | opt |
| [`create_idle_behaviour_tick_skip`](#create_idle_behaviour_tick_skip) | Create 6.0.8 | BOTH | 1.0.49 | opt |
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

**Fixed in 1.1.2.** Create: Andesite Abound and Create: Wheels Upon Chairs replace Create's extraction loop in this method with their own, and this control ran Create's loop instead, so their funnels moved items in other batch sizes and an exact-amount filter could pull a different item. The control now steps aside next to them, with one log line; both already skip empty slots themselves.

---

### create_single_pass_extraction

**Since:** 1.0.30 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`InvManipulationExtractMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/InvManipulationExtractMixin.java), [`FilteringBehaviourAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_logistics/FilteringBehaviourAccessor.java)

**Create funnels extract in one pass.** When a funnel takes items out of an inventory, Create first runs the whole extraction simulated and then again for real. For funnels with no filter or a plain item filter on Forge's and Minecraft's own inventory classes, the simulated pass changes nothing, so the real pass alone gives the same items and leaves the same inventory. Since 1.0.34 it also works on its own: with create_item_helper_empty_slots switched off (or skipped), double chests and sided inventories (furnaces, brewing stands, shulker boxes) keep Create's own two passes instead of stopping the server.

**Idea:** Create PR #9706 (1.21.1) and Create Repair, idea text only

**Measured:** a funnel taking one item from a chest 257 -> 212 ns (item in the first slot), 724 -> 393 ns (last slot); 30,000 funnel extraction cases identical (results, contents, call logs)

---

### create_idle_behaviour_tick_skip

**Since:** 1.0.49 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`SmartBlockEntityIdleTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_coo49/SmartBlockEntityIdleTickMixin.java), [`BehaviourIdleStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_coo49/BehaviourIdleStateMixin.java)

**Create: block entity behaviours that do nothing per tick are skipped.** Every Create block entity ticks each of its behaviours (scroll values, filters, brackets, links, advancements, belt inputs...) on every tick, on both sides. About half of Create's behaviour classes do nothing in that tick except count down a private timer for a "lazy tick" they do not use. The switch ticks only the behaviours whose class does real work per tick (one that overrides the tick or the lazy tick), in the same order, so every behaviour that does work runs exactly as before. Block entities that walk their behaviours their own way are left alone. Exact variant: the countdown of a behaviour that does nothing per tick is no longer counted down; nothing reads it.

**Idea:** Collections Of Optimizations (create.skipIdleBehaviourTicks), idea text only

With Collections Of Optimizations: COO's create.skipIdleBehaviourTicks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes, 4,000 block entities x 200 ticks (every tenth with its own behaviour walk): identical tick and lazy-tick call sequences, exceptions and counters on every working behaviour (12,494 checks). One block entity tick with 3 idle + 1 working behaviour 17.7 -> 12.6 ns, 6 + 1: 25.7 -> 16.1 ns (Core Ultra 9 285K, Core Ultra 9 285K, interleaved medians).

**Since 1.1.3** this control stands down next to Stellar Create Optimization 1.0.3 and newer, which skips the same ticks, with one `INFO` line.

---

### create_big_outline_probe_dedupe

**Since:** 1.0.49 · **Target:** Create 6.0.8 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BigOutlineDedupeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_outline_coo49/BigOutlineDedupeMixin.java)

**Create: the big-outline pick reads each block once per look.** On every frame Create follows your line of sight block by block to find the blocks whose outline reaches past their own block (water wheels, large cogs and the like), and at every step it reads all 27 blocks around that step. Two neighbouring steps share up to 18 of those 27 blocks, so most of them were read and checked one step earlier. That check found nothing (Create only takes the next step when nothing was found), and the world does not change during the look, so checking them again cannot find anything either. The switch skips those repeated reads. The block you end up looking at, and the outline Create draws, are the same. None of Create's code is copied.

**Idea:** Collections Of Optimizations (create.dedupeBigOutlineProbes), idea text only

With Collections Of Optimizations: COO's create.dedupeBigOutlineProbes makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): 40,000 random looks, 19,904 of them hitting a big outline, gave the same block, face, point and trace result; block reads per look 172 -> 75 on average; one 5-block look 2.20 -> 1.66 us.

---

### create_cutting_recipe_names

**Since:** 1.1.3 · **Target:** Create 6.0.8 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`RuntimeDataGeneratorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/create_cutting_names/RuntimeDataGeneratorMixin.java)

**Create: item names are checked for wood words before the expressions run.** Every time data packs load (opening a world, /reload), Create tests the name of every registered item against three regular expressions to add cutting recipes for logs and stems. The expressions try every position of every name, although nearly no item is a log. With the switch a plain text check comes first: a name without the words an expression needs cannot match and is skipped. Every other name still runs through the expressions of Create, so the recipes and tags are the same.

**Idea:** Collections Of Optimizations (create.cacheRuntimeData), idea text only; the code is ours

**Measured:** one pass over the 33,185 item names of a large pack 248 -> 11 ms (warmed up, same Create expressions); 0 names missed among them and among 20 million made-up names.
