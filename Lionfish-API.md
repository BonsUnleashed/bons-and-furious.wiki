# Lionfish API

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **Lionfish API** (mod id `lionfishapi`; the library of L_Ender's Cataclysm): model boxes are drawn without new vectors per vertex (tested with 3.0), and the fluid-walk check reads its cells without throwaway arrays (tested with 2.8; 3.0 has the same check). Since 1.0.36 two more serve L_Ender's Cataclysm's models (tested with 2.8): each model keeps its part list and the bones it found, and keyframes reuse their maps and transforms. Since 1.0.49 (tested with 2.8; 3.0 is the same) the fluid render-layer event it posts for every water and lava block of a built chunk section is skipped while no mod listens for it, and on the render thread model boxes rotate without a new quaternion each time. A trade-off that ships switched off writes each model box into Embeddium's buffer in one block: faster without a shader pack, but 2 to 12 % slower per box with one. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`lionfish_model_animator`](#lionfish_model_animator) | Lionfish API 2.8 | CLIENT | 1.0.36 | opt |
| [`lionfish_model_parts`](#lionfish_model_parts) | Lionfish API 2.8 (L_Ender's Cataclysm 3.16 models) | CLIENT | 1.0.36 | opt |
| [`lionfishapi_box_rotation_reuse`](#lionfishapi_box_rotation_reuse) | Lionfish API 2.8 (3.0 identical) | CLIENT | 1.0.49 | opt |
| [`lionfishapi_fluid_render_event_gate`](#lionfishapi_fluid_render_event_gate) | Lionfish API 2.8 (3.0 identical) | CLIENT | 1.0.49 | opt |
| [`lionfishapi_fluid_walk_scan`](#lionfishapi_fluid_walk_scan) | Lionfish API 2.8 (3.0 has the same check) | BOTH | 1.0.30 | opt |
| [`lionfishapi_model_bulk_vertices`](#lionfishapi_model_bulk_vertices) | Lionfish API 2.8 (also checked on 3.0) with Embeddium 0.3.31 | CLIENT | 1.0.49 | change |
| [`lionfishapi_model_vertices`](#lionfishapi_model_vertices) | LionfishAPI 2.8 (L_Ender's Cataclysm) | CLIENT | 1.0.28 | opt |

---

### lionfishapi_model_vertices

**Since:** 1.0.28 · **Target:** LionfishAPI 2.8 (L_Ender's Cataclysm) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LionfishBoxVerticesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/citadel/LionfishBoxVerticesMixin.java)

**LionfishAPI model boxes without new vectors per vertex.** LionfishAPI carries the same model-box loop as Citadel; the same two vectors now come from one reused vector on the render thread, as in [`citadel_model_vertices`](Citadel#citadel_model_vertices).

**Measured:** as citadel_model_vertices (the same proof covers both libraries). With Collections Of Optimizations (tested 4.6, client): its options lionfishapi.fastModelRender and lionfishapi.reuseBoxRotations draw the same boxes their own way. While either is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which (since 1.0.36).

---

### lionfishapi_fluid_walk_scan

**Since:** 1.0.30 · **Target:** Lionfish API 2.8 (3.0 has the same check) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`LionfishFluidWalkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fluidwalk_c2/LionfishFluidWalkMixin.java)

**Lionfish API: the fluid-walk check reads its cells without throwaway arrays.** Lionfish API (it comes with L_Ender's Cataclysm) checks, for every mob that moves without rising, whether it stands on a fluid it can walk over. Each check built 13 small arrays and 12 block positions, about 0.8 KB of garbage, and read 12 cells although only 6 are different. The check now reads the 6 cells once each, in the same order, with no garbage. A cell is skipped only where reading it again could not change anything (its chunk was read just before and nothing else ran in between); on a chunk's edge, or if the mob changes block during the check, it reads all 12 as before. Same fluid, same height, the same stand-on-fluid event, same result. (The profiler's "getChunk" counter, counted only while /debug or /perf runs, sees the 6 skipped repeat lookups less.)

**Measured:** offline on the transformed Entity, 1.5 million checks with identical results, events, mob state and chunk bookkeeping; dry ground 832 -> 0 bytes and about half the time per check (161-199 -> 79-122 ns over two runs), standing in water 11.3 -> 6.1 us. Before, the check was 0.45-0.6% of the server thread and 0.8% of its allocation in our pack.

---

### lionfish_model_parts

**Since:** 1.0.36 · **Target:** Lionfish API 2.8 (L_Ender's Cataclysm 3.16 models) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`AdvancedEntityModelPartsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lionfish_models/AdvancedEntityModelPartsMixin.java)

**Lionfish models keep their part list and found bones.** Every Lionfish model builds a new list of all its parts every frame to reset its pose, and keyframe animations build it again and stream it once per animated bone to find that bone by name. For the 79 Cataclysm models whose part list is made of final fields only (bytecode of each), the first list is kept and reused, and a found bone is kept while it still carries that name (no mod in the pack renames model parts). Other models run as before.

**Idea:** Collections Of Optimizations (lionfishapi.cacheModelParts), idea text only; bone memo: ours

**Measured:** one Wadjet idle keyframe pass 4,741 ns, 9,472 B -> 761 ns, 768 B; pose reset 175 ns, 592 B -> 123 ns, 0 B (74 parts); 13,183 checks identical, shadow 48,543 checks, 0 mismatches (Core Ultra 9 285K).

---

### lionfish_model_animator

**Since:** 1.0.36 · **Target:** Lionfish API 2.8 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ModelAnimatorReuseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lionfish_models/ModelAnimatorReuseMixin.java)

**Lionfish keyframes reuse their maps and transforms.** While a Cataclysm boss attacks, every keyframe copies its map of part transforms into a second map and makes a new transform for every animated part. The two maps now trade places and dropped transforms, reset to zero, are reused: the same map contents and the same part positions after every keyframe.

**Idea:** Collections Of Optimizations (lionfishapi.leanModelAnimator), idea text only

**Measured:** allocation while attacking 3,570 -> 1,066 B (Ignis), 9,587 -> 2,915 B (Leviathan) per animate call, time unchanged; 30,001 checks identical over 6,000-frame sequences of five bosses (Core Ultra 9 285K).

---

### lionfishapi_model_bulk_vertices

**Since:** 1.0.49 · **Target:** Lionfish API 2.8 (also checked on 3.0) with Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`AdvancedBoxBulkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lionfishapi_bulk_c49/AdvancedBoxBulkMixin.java)

**Lionfish API models written in one block into Embeddium's buffer.** L_Ender's Cataclysm draws its bosses, mobs and 3D items through Lionfish API, which hands each corner of every model box to the game in its own call (24 calls per cube). With the switch on, a box drawn into Embeddium's own entity buffer is written in one block through Embeddium's vertex writer; the bytes in the buffer are the same as before.

**Trade-off** (off by default): faster model drawing without a shader pack (one cube 382.8 -> 332.4 ns per box, three cubes 1,002.8 -> 565.9 ns); with a shader pack it checks once per box and is 2 to 12 % slower per box (Ryzen 9 3900X 471.5 -> 486.9 ns, Core Ultra 9 285K 240.5 -> 269.3 ns).

**Idea:** Collections Of Optimizations (lionfishapi.fastModelRender), idea text only

With Collections Of Optimizations: COO's lionfishapi.fastModelRender makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Lionfish API's own class with Embeddium's buffer classes and our two other Lionfish switches applied alongside: 12,000 random boxes in six kinds and 400 fixed-colour and broken-box cases gave the same bytes, vertex counts and exceptions as the game (34,413 checks, 0 failures); per box, one JVM per case, 15 interleaved rounds, median of 3 to 7 JVMs (Ryzen 9 3900X; on a Core Ultra 9 285K one cube 203.5 -> 163.0 ns, three cubes 517.1 -> 292.4 ns).

**Ships switched off.** Set the key to `true` to use it.

---

### lionfishapi_fluid_render_event_gate

**Since:** 1.0.49 · **Target:** Lionfish API 2.8 (3.0 identical) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LionfishFluidEventGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lionfishapi_c49/LionfishFluidEventGateMixin.java)

**Lionfish API: no fluid render-layer event while nothing listens for it.** For every water and lava block of every chunk section the game builds, Lionfish API creates an event asking mods for the fluid's render layer and posts it on Forge's event bus, and changes the layer only when a listener answers. The switch skips that event while the bus holds no listener for it (checked on the bus's live listener list, which follows every registration), so the layer stays the game's own, as it did; once any mod listens, the event is posted as before.

**Idea:** Collections Of Optimizations (lionfishapi.skipIdleFluidRenderEvent), idea text only

With Collections Of Optimizations: COO's lionfishapi.skipIdleFluidRenderEvent makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 27 fluid states x 4 layers in 7 listener setups (none, one that changes the water layer, one that answers nothing, listeners added and removed at run time, the bus check switched off): the same layer every time; one fluid lookup 15.5 -> 9.3 ns and 56 -> 24 bytes without a listener (9 rounds, interleaved, median).

---

### lionfishapi_box_rotation_reuse

**Since:** 1.0.49 · **Target:** Lionfish API 2.8 (3.0 identical) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`LionfishBoxRotationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lionfishapi_c49/LionfishBoxRotationMixin.java), [`LionfishPartRotationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lionfishapi_c49/LionfishPartRotationMixin.java)

**Lionfish API: model boxes rotate without new quaternions.** Every model box of Cataclysm's bosses, mobs and 3D items is positioned on every frame, and each rotation made a new quaternion that the pose stack only reads once. On the render thread those rotations now fill one reused quaternion with the same calculation, so the pose stack receives the same four numbers; other threads and other rotation axes allocate as before. What is drawn does not change.

**Idea:** Collections Of Optimizations (lionfishapi.reuseBoxRotations), idea text only

With Collections Of Optimizations: COO's MixinLionfishModelBoxRender also changes AdvancedModelBox.translateAndRotate in a way that cannot run together with this switch. Whenever COO's own mixin plugin applies it this switch steps aside (COO leaves it out next to Bons and Furious today); otherwise this switch applies and leaves COO's change out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 80,000 random box positionings on the render thread and another thread give the same pose and normal matrices (81,513 checks, 0 failures); a box with three angles 190.84 -> 184.90 ns and 248 -> 152 bytes, a basic part 134.37 -> 127.43 ns and 184 -> 152 bytes per call (7 child-JVM rounds each, alternating, median).
