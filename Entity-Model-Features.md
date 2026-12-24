# Entity Model Features

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Thirteen controls for **Entity Model Features 3.2.4** (mod id `entity_model_features`, LGPL-3.0), all client-side: block-entity type strings built once, the animation compiler's variable lists indexed, model-part lookups remembered during each model setup, and cube vertices transformed in one reused vector. Since 1.0.36 the hand-attachment walk is skipped where no part below has an attachment, animation variables are read without a new `Float`, and a fix lets calm mobs leave the anger-time table. Since 1.0.45 animation tokens that cannot be numbers no longer throw an exception first. Since 1.0.49 two trade-offs ship switched off (both also for 3.3.10 and 3.3.12): `nbt()` conditions of custom models are evaluated once per game tick instead of every frame, so a model reacts to a change of the mob's data up to one tick later, and during a resource reload missing model files are answered from EMF's own file list instead of asking every pack, which leaves out Minecraft's log warning for such a file. Since 1.1.3 animation lines are read without character streams and regular expressions, so resource packs with many animated models load faster, and with a shader pack a whole model cube is written into the vertex buffer at once. The sections distinguish per-call benchmarks from complete frame measurements. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`emf_anger_map_prune`](#emf_anger_map_prune) | Entity Model Features 3.2.4 | CLIENT | 1.0.36 | fix |
| [`emf_arm_walk_gate`](#emf_arm_walk_gate) | Entity Model Features 3.2.4 (+ Embeddium 0.3.31) | CLIENT | 1.0.36 | opt |
| [`emf_block_entity_type_string`](#emf_block_entity_type_string) | Entity Model Features 3.2.4 | CLIENT | 1.0.21 | opt |
| [`emf_cube_quad_direct`](#emf_cube_quad_direct) | Entity Model Features 3.2.4 with Oculus 1.8.0 and Embeddium 0.3.31 | CLIENT | 1.1.3 | opt |
| [`emf_cube_vertex_vector`](#emf_cube_vertex_vector) | Entity Model Features 3.2.4 | CLIENT | 1.0.29 | opt |
| [`emf_hierarchical_id_memo`](#emf_hierarchical_id_memo) | Entity Model Features 3.2.4 | CLIENT | 1.0.26 | opt |
| [`emf_listed_resource_misses`](#emf_listed_resource_misses) | Entity Model Features 3.2.4 (also 3.3.10 and 3.3.12) | CLIENT | 1.0.49 | change |
| [`emf_nbt_tick_memo`](#emf_nbt_tick_memo) | Entity Model Features 3.2.4 (also 3.3.10 and 3.3.12) | CLIENT | 1.0.49 | change |
| [`emf_plain_char_reader`](#emf_plain_char_reader) | Entity Model Features 3.2.4 | CLIENT | 1.1.3 | opt |
| [`emf_token_number_precheck`](#emf_token_number_precheck) | Entity Model Features 3.2.4 | CLIENT | 1.0.45 | opt |
| [`emf_variable_default_unboxed`](#emf_variable_default_unboxed) | Entity Model Features 3.2.4 | CLIENT | 1.0.36 | opt |
| [`emf_variable_index`](#emf_variable_index) | Entity Model Features 3.2.4 | CLIENT | 1.0.26 | opt |
| [`emf_variable_name_checks`](#emf_variable_name_checks) | Entity Model Features 3.2.4 | CLIENT | 1.1.3 | opt |

---

### emf_block_entity_type_string

**Since:** 1.0.21 · **Mixin:** [`BlockEntityTypeStringMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf/BlockEntityTypeStringMixin.java) · **Helper:** [`bons.furious.patch.emf.TypeStrings`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/emf/TypeStrings.java)
**Patched:** `traben.entity_model_features.models.animation.state.EMFEntityRenderStateViaReference.typeString`

**What upstream did.** EMF looks up the model variation roots of every rendered block entity by a type string, which for block entities it rebuilt every frame as `BlockEntityType.toString()` (class name, `@`, identity hash) and then hashed again as a map key.

**What the patch does.** Redirects that one call to a helper that builds the string once per `BlockEntityType` and returns the same equal string afterwards, but only when the block entity uses EMF's own `BlockEntity` implementation of the method and the type's class keeps `Object`'s `toString`, `hashCode` and `equals` (checked once per class through `MethodHandles`). Entities, and any block entity or type class with its own versions, keep EMF's method. No EMF code is copied.

**What stays the same.** The string, and therefore the map lookups: in the 1.0.21 client run all 376 loaded block entities gave the same string through the patch as through EMF's method, all of them on the fast path.

**Measured.** 69 → 10 ns per rendered block entity; 0.19 % of the render thread in a storage-heavy client profile.

**Since 1.1.2.** Entity Model Features 3.3.16 and newer keep the block entity type string themselves, so on those builds this control stands down with one `INFO` line (`fixed upstream in entity_model_features 3.3.16, stands down`). On older builds it works as before.

---

### emf_hierarchical_id_memo

**Since:** 1.0.26 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`HierarchicalIdMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_compile/HierarchicalIdMemoMixin.java)

While EMF sets up a model variant's animations it looks up the part named at the start of every animation line and every part an expression uses. Most lines of Fresh Animations' models set variables (var.*, varb.*), not parts, so each of those lookups missed twice and then went through every part name with several string operations, hundreds of times per variant. Within one setup the answers for that setup's part list are now remembered by name, a miss included. The part list is built before the first lookup and only read afterwards, so every answer is the one EMF computes; any other list, and every lookup outside a setup, goes to EMF's own code.

**Measured:** in game, 692 000 of its lookups checked against a fresh original lookup all returned the same part; with emf_variable_index it took the entity-renderer rebuild from 15.1-16.6 s to 8.8 s. Offline over all 253 animated models: identical answers; the lookups of one player variant setup 4.7 -> 0.11 ms.

---

### emf_variable_index

**Since:** 1.0.26 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`VariableIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_compile/VariableIndexMixin.java)

EMF compiles every animated entity model variant into bytecode at each resource reload. Its variable handler kept the variable names in two lists, answered every variable reference with two list scans, and after every animation line compared every number variable with every true/false variable to check that no name was both. With Fresh Animations' player models (370-840 lines, about 500 and 90 names per variant, compiled again for every renderer that bakes a player layer) that was millions of string comparisons per variant. The handler now keeps two name-to-slot maps beside the lists and remembers whether a name ever landed in both: the same slots, the same lists and the same errors in the same order.

**Measured:** in game with Fresh Animations and its add-ons, rebuilding the entity renderers (every EMF animation compile, as at a resource reload) took 8.8 s instead of 15.1-16.6 s with this switch and emf_hierarchical_id_memo together, and 5.1 million of its answers checked against the original in game all matched. Offline on all 253 animated models plus 3 000 random sequences: identical slots, emitted code, lists and errors.

---

### emf_cube_vertex_vector

**Since:** 1.0.29 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EmfCubeVertexVectorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_vertices/EmfCubeVertexVectorMixin.java)

**EMF model cubes transform their vertices in one reused vector.** Entity Model Features draws its custom model cubes (Fresh Animations and other EMF models) by creating a new vector for every vertex of every cube on every frame, and in play the JVM does not optimise it away: with many mobs on screen it was the largest single source of the render thread's garbage. On the render thread each vertex now goes through one reused vector holding the same four numbers, transformed by EMF's own call, so every vertex gets the same position. Other threads still create their own vector.

**Measured:** offline on the transformed class 1,083,028 vertex calls (60,000 cube renders, nested renders and another thread included) identical to the bit; 32 -> 0 bytes and 13.3 -> 11.5 ns per vertex with the client's ZGC when the JVM keeps the vector (as it does in play), no change when it removes it. EMF allocated 710 MB of these vectors in 38 s, 14.9% of the render thread's allocation, in the 1.0.26 client recording's crowded-mobs window.

---

### emf_arm_walk_gate

**Since:** 1.0.36 · **Target:** Entity Model Features 3.2.4 (+ Embeddium 0.3.31) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`EmfArmWalkGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_render/EmfArmWalkGateMixin.java), [`EmfPartAttachmentsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_render/EmfPartAttachmentsAccessor.java), [`EmfModelPartChildrenAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_render/EmfModelPartChildrenAccessor.java), [`EmfPoseCacheAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_render/EmfPoseCacheAccessor.java)

**Entity Model Features: custom model parts skip the hand-attachment walk when nothing below them has an attachment.** Before it draws, every custom model part (Fresh Animations and other EMF packs) walks its whole subtree looking for hand-item attachments: a pose push, a move and turn, the same walk for each child with a new lambda, a pose pop. Each part below repeats this for its own subtree, in every pass that draws the mob (main, shadow, emissive). When no part below has an attachment, the walk changes nothing but pushing and popping poses in pairs, so the switch skips it. It checks that per call (a plain PoseStack with Embeddium's pose cache off, plain EMF parts without attachments all the way down) and walks as before in every other case.

**Idea:** ours

**Measured:** all 128 Fresh Animations 1.10.4 models, 20 passes each per round, 31 rounds: 1,785 ns and 7,508 bytes per model pass before, 424 ns and 32 bytes after; 20,279 walks compared with the real walk, 0 differences (Core Ultra 9 285K).

---

### emf_variable_default_unboxed

**Since:** 1.0.36 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EmfVariableDefaultMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_render/EmfVariableDefaultMixin.java)

**Entity Model Features: animation variables are read without a new Float for the default value.** EMF reads an entity's animation variable with getOrDefault(name, default), which wraps the default value in a new Float on every read, whether the variable is stored or not, and animation packs read these many times per mob per frame. The switch looks the name up with one shared marker object as the default and returns the stored number, or the default when the marker comes back. Every result is the same, including a stored null (the same exception), and maps other than EMF's HashMap keep the original call.

**Idea:** AzureLib changelog, idea text only

**Measured:** 2,000,000 reads per round, 31 rounds: 8.7 -> 4.8 ns and 16 -> 0 bytes per read for stored variables, 8.1 -> 4.2 ns and 16 -> 0 bytes for missing ones; 48,000 reads compared over four map kinds, 0 differences (Core Ultra 9 285K).

---

### emf_anger_map_prune

**Since:** 1.0.36 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`EmfAngerMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_render/EmfAngerMapMixin.java), [`EmfMathAngerMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_render/EmfMathAngerMapMixin.java)

**Entity Model Features: the anger-time table forgets mobs whose anger ended [FIX].** EMF remembers the highest anger time it has seen for each mob (by UUID) in a table that lives until the game closes, so anger animations can count down. When a mob is calm it stores 0 for that mob instead of removing it, so every neutral mob ever drawn with a model that uses anger (wolves, bees, piglins, endermen, many modded mobs) keeps an entry forever. The switch removes the entry instead; every read of the table treats a missing mob as 0, so every animation value stays the same and only the memory goes.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations: COO's emf.dropZeroAngerEntries makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 10,000 calm neutral mobs drawn once leave 10,000 entries before and 0 after; 200 random sequences gave 80,000 identical anger-time results (Core Ultra 9 285K).

**Since 1.1.2.** Entity Model Features 3.3.13 and newer remove an ended entry themselves (Entity Model Features pull request 611), so on those builds this control stands down with one `INFO` line (`fixed upstream in entity_model_features 3.3.13, stands down`). On older builds it works as before.

---

### emf_token_number_precheck

**Since:** 1.0.45 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EmfTokenPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/number_prechecks/EmfTokenPrecheckMixin.java)

**EMF animation tokens without exceptions.** EMF hands every token of every animation expression to the float parser and learns from the thrown exception that a token is a variable: 59,524 exceptions with full stack traces per model load pass in this pack (Fresh Animations alone 46,108). A token that cannot be a number (checked against the float grammar of JDK 21 and 25) now goes into EMF's own catch block without a stack trace; every other token is parsed as before. The catch block never reads the exception, so the same variables and constants come out.

**Idea:** Collections Of Optimizations (emf.parseTokensWithoutExceptions), idea text only; second grammar test ours

With Collections Of Optimizations (tested 5.1, client): its option emf.parseTokensWithoutExceptions changes the same number parse. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** one model load pass 239.2 -> 147.8 ms (80 extra stack frames: 349.7 -> 186.2 ms), 57-146 MB less allocation per pass; 1,024,315 strings x 2 JDKs and 93,662 real-class calls identical (Core Ultra 9 285K, JDK 25)

---

### emf_nbt_tick_memo

**Since:** 1.0.49 · **Target:** Entity Model Features 3.2.4 (also 3.3.10 and 3.3.12) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`EmfNbtTickMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_lean/EmfNbtTickMemoMixin.java)

**EMF nbt() animation conditions are evaluated once per game tick.** A custom entity model can switch parts on a mob's data with nbt(key, query); EMF asks ETF to search the mob's NBT for it every time the animation is evaluated, which is every frame, so at 120 fps each such condition of each drawn mob is searched six times per game tick. With the switch on, the first answer of a tick for each mob and condition is kept for the rest of that tick and the next tick searches again; resource packs without nbt() conditions are not affected.

**Trade-off** (off by default): a model reacts to a change of the mob's data (equipment, name, other NBT) up to one game tick (1/20 s) later, and ETF's print-mode log lines for such a condition appear once per tick instead of once per frame.

**Idea:** Collections Of Optimizations (emf.cacheNbtPerTick), idea text only

With Collections Of Optimizations: COO's emf.cacheNbtPerTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 155.2 -> 53.2 ns and 544 -> 164 bytes per condition evaluation at six frames per tick (Core Ultra 9 285K); 9,600 evaluations per EMF build (3.2.4, 3.3.10, 3.3.12) with mob data changing between frames: off identical to EMF as shipped, on equal to the first answer of each tick.

**Ships switched off.** Set the key to `true` to use it.

---

### emf_listed_resource_misses

**Since:** 1.0.49 · **Target:** Entity Model Features 3.2.4 (also 3.3.10 and 3.3.12) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`EmfListedMissesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_lean/EmfListedMissesMixin.java)

**EMF answers missing model files from its own file list.** On every resource reload EMF lists all files under emf/cem and optifine/cem once, but for every model, texture or properties file that is not in that list it still asks each resource pack in turn whether the file exists; nearly every such question is a miss, thousands per reload. With the switch on such a miss is answered from EMF's own list, but only while every pack is the vanilla pack, a zip resource pack or a mod jar (their lists name exactly the files they serve); with any other kind of pack (a folder pack, a generated pack) the switch stands aside for that reload.

**Trade-off** (off by default): a model file that does not exist no longer writes Minecraft's "not found, but was filtered by pack" warning to the log, and a folder inside a zip pack or mod jar that is named like a model file (for example "creeper.jem/") counts as absent. Files that exist are found exactly as before.

**Idea:** Collections Of Optimizations (emf.indexedResourceExists), idea text only

With Collections Of Optimizations: COO's emf.indexedResourceExists makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a reload with 3,450 EMF questions (3,259 misses) over 60 zip packs: 20.8 -> 3.3 ms and 81 -> 12 MB allocated (Core Ultra 9 285K, EMF 3.2.4 and 3.3.12); every answer identical except the folder case; with a folder pack in the stack nothing changes.

**Ships switched off.** Set the key to `true` to use it.

---

### emf_plain_char_reader

**Since:** 1.1.3 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`PlainExpressionCharsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_expression_parser/PlainExpressionCharsMixin.java), [`PlainArgumentCharsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_expression_parser/PlainArgumentCharsMixin.java)

**EMF animation expressions read without character streams.** EMF reads every animation expression, and again every bracket and every method argument inside it, through a Java stream of characters: several nested calls and buffers per character. With the switch it walks over the text itself and cuts the text of a bracket out in one piece. The parser sees the same characters in the same order, so the same animations come out.

**Idea:** Collections Of Optimizations (emf.compiledPatterns), idea text only; the code is ours

**Measured:** outside the game, all 14,894 animation lines of six resource packs read once on one thread, Core Ultra 9 285K: 236 -> 164 ms and 576 -> 524 MB of short-lived memory; with emf_variable_name_checks too 95 ms and 264 MB. The first pass after a start: 500 -> 436 ms, with both 358 ms. 52,980 real lines, 60,000 damaged ones and 400,000 random texts gave the same animations, the same log lines and the same errors.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `emf.compiledPatterns` is on, with one log line, because both change the same call and only one of them can. The rule comes from its patch list and option texts; the two mods were not run together.

---

### emf_variable_name_checks

**Since:** 1.1.3 · **Target:** Entity Model Features 3.2.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`FactoryNameCheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_expression_parser/FactoryNameCheckMixin.java), [`TokenNameCheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf_expression_parser/TokenNameCheckMixin.java)

**EMF variable names checked without regular expressions.** For every variable in an animation expression EMF asks up to five regular expressions ("is this a model part value, an entity variable, a render variable, a global variable, does it start with a digit") and compiles each of them anew at every question. With the switch plain character checks answer, which accept exactly the same names.

**Idea:** Collections Of Optimizations (emf.compiledPatterns), idea text only; the code is ours

**Measured:** outside the game, all 14,894 animation lines of six resource packs read once on one thread, Core Ultra 9 285K: 236 -> 165 ms and 576 -> 317 MB of short-lived memory; with emf_plain_char_reader too 95 ms and 264 MB. The first pass after a start: 500 -> 421 ms, with both 358 ms. 20 million random names, 1.9 million short ones and every name of the packs got the same answer as from the regular expressions.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `emf.compiledPatterns` is on, with one log line, because both change the same call and only one of them can. The rule comes from its patch list and option texts; the two mods were not run together.

---

### emf_cube_quad_direct

**Since:** 1.1.3 · **Target:** Entity Model Features 3.2.4 with Oculus 1.8.0 and Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EmfCubeQuadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_entity_quad/EmfCubeQuadMixin.java)

**Entity Model Features: a whole model cube written at once with shaders on.** Entity Model Features draws its custom mob models cube by cube, corner by corner. With a shader pack the switch hands a whole cube to the vertex buffer in one step: room is reserved once, the corners are written with the same arithmetic, and the counters move once. The bytes are the same as before. It needs oculus_entity_quad_direct and falls back to the normal way whenever that switch would.

**Idea:** ours

**Measured:** outside the game, with oculus_entity_quad_direct on both times: a quad 283 -> 176 ns (Ryzen 9 3900X), 128 -> 87 ns (Core Ultra 9 285K). 495,000 quads compared with the normal way, every byte the same. The gain in frames per second is not measured yet.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `emf.fastModelRender` is on, with one log line, because both make the same change. The rule comes from its patch list and option texts; the two mods were not run together.
