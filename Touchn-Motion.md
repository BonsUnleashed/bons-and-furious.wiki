# Touch'n Motion

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Touch'n Motion 1.0.4** (mod id `touch_n_motion`), both client-side: its floor raycasts (up to 289 per balance step) and step raycasts walk the same blocks with Minecraft's own ray walk and one collision context per player and frame, without a clip context each and without reading fluids they ignore. The second switch, which needs the first, gives the wall, support and crouch probes the same path and lets the floor probes of one frame read each block and its shape once. Every hit is the same; neither switch is applied with Valkyrien Skies installed. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`touchnmotion_ground_probe_direct`](#touchnmotion_ground_probe_direct) | Touch'n Motion 1.0.4 | CLIENT | 1.0.49 | opt |
| [`touchnmotion_pose_block_memo`](#touchnmotion_pose_block_memo) | Touch'n Motion 1.0.4 | CLIENT | 1.0.49 | opt |

---

### touchnmotion_ground_probe_direct

**Since:** 1.0.49 · **Target:** Touch'n Motion 1.0.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`TnmProbeFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmProbeFrameMixin.java), [`TnmStrideProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmStrideProbeMixin.java), [`TnmFloorProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmFloorProbeMixin.java)

**Touch'n Motion: ground probes without a clip context each.** Touch'n Motion finds the floor under a player's feet with up to 289 short raycasts per balance step and checks a step with 27 per leg, every frame the player moves; each one builds a clip context and a collision context (the player's sneak flag, height and held item) and reads every crossed block's fluid, although these raycasts ignore fluids. With this switch, while a frame draws, these raycasts walk the same blocks with Minecraft's own ray walk, ask each block for the same collision shape with one collision context per player and frame, and leave the fluid read out; every hit (position, face, block, inside) is the same. With Valkyrien Skies installed (it gives every level its own raycast) the switch is not applied; on a level where another mod has its own raycast the raycasts run as shipped.

**Idea:** Collections Of Optimizations (touchnmotion.fastStrideProbe, touchnmotion.fastFloor), idea text only

With Collections Of Optimizations: COO's touchnmotion.fastFloor, touchnmotion.fastStrideProbe makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Touch'n Motion's real classes against its own classes as the jar ships them (stand-in level and players; Core Ultra 9 285K, 21 interleaved child-JVM rounds, A/A 0.96-1.01): TerrainBalance.floor in a 289-sample frame 279.3 ns 896 B -> 234.5 ns 711 B per floor (median 1.16x, both switches), Stride.level 154.5 ns 326 B -> 132.8 ns 254 B per call (1.16x); where it steps aside (a level with another mod's raycast) a probe costs 1-5 % more (floor 218.4 -> 228.9 ns), hence not applied with Valkyrien Skies; 3,000 random worlds (every block state that works offline, fluids, sneaking, held scaffolding, boots, falls), 1.6 million calls, 0 differences

---

### touchnmotion_pose_block_memo

**Since:** 1.0.49 · **Target:** Touch'n Motion 1.0.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`TnmMemoFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmMemoFrameMixin.java), [`TnmFloorMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmFloorMemoMixin.java), [`TnmWallSurfaceMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmWallSurfaceMemoMixin.java), [`TnmSupportSearchMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmSupportSearchMemoMixin.java), [`TnmWallSqueezeMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/touchnmotion_c49/TnmWallSqueezeMemoMixin.java)

**Touch'n Motion: floor probes read each block once per frame; wall and support probes without a clip context.** Touch'n Motion's 81 to 289 floor samples per balance step cross the same few blocks again and again and look up each block and its shape every time; its wall, support and crouch probes build a clip context each, like the floor probes. With this switch the floor probes of one frame read each block, its collision shape and a fence's outline once and reuse them until the frame ends (blocks cannot change while a frame draws), and the wall, support and crouch probes take the direct probe of touchnmotion_ground_probe_direct; every result is the same. Does nothing without that switch, and is not applied with Valkyrien Skies installed.

**Idea:** Collections Of Optimizations (touchnmotion.blockMemo), idea text only

With Collections Of Optimizations: COO's touchnmotion.blockMemo makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (same harness): with touchnmotion_ground_probe_direct, the memo takes TerrainBalance.floor from 217.4 to 192.4 ns and 740 to 663 B per floor; WallSurface.clip 343.6 -> 323.7 ns per call (1.09x) against the jar's own classes; 2.07 million block reads reused, 0 differences
