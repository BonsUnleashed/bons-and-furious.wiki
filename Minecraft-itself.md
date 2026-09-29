# Minecraft itself

Three controls patch vanilla Minecraft 1.20.1 classes. Two are pure equivalences; the third (`frame_pacing`) deliberately changes *when* the client waits for its FPS limiter and is the one entry on this page you may want to switch off if you prefer stock timing.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`terrain_density_memo`](#terrain_density_memo) | `NoiseChunk`, `DensityFunctions$HolderHolder` | BOTH | 1.0.2 | optimization |
| [`vanilla_data_merge_unchanged`](#vanilla_data_merge_unchanged) | `DataCommands` (`/data merge`) | BOTH | 1.0.0 | optimization |
| [`frame_pacing`](#frame_pacing) | `Minecraft.runTick` | CLIENT | 1.0.5 | timing change |

---

### terrain_density_memo

**Target:** Minecraft 1.20.1 world generation · **Side:** BOTH · **Since:** 1.0.2 · **Kind:** optimization
**Patched:** `net.minecraft.world.level.levelgen.NoiseChunk` (router mapping) and `DensityFunctions$HolderHolder.mapAll` via the Mixins `NoiseChunkMixin` and `HolderHolderMixin` in `terrain_efficiency.mixins.json`; helper [`agentcraft.terrain.MemoizingVisitor`](https://github.com/dialectikproductions/bons-and-furious/blob/main/src/agentcraft/terrain/MemoizingVisitor.java)

**What upstream did.** Every `NoiseChunk` (one per chunk column being prepared) re-maps the world's density-function graph through a visitor so that noise functions are wired to that chunk's coordinates. The graph is a DAG in which `HolderHolder` nodes (references to registry-held functions) are shared by many parents. Vanilla's visitor transforms each shared node again every time it is reached, so one traversal transforms the same sub-graph many times and allocates a fresh copy each time.

**What the patch does.** The visitor used during one `NoiseChunk` preparation is wrapped in an identity-keyed memo: the first time a shared node is reached it is transformed and remembered; every later reference within the same traversal reuses that result. The memo belongs to exactly one traversal and is discarded with it. It is never shared between chunks, worlds, seeds or worker threads, so there is no cross-chunk state and nothing to invalidate.

**What stays the same.** The noise math, the coordinates, the terrain settings, random-number consumption, structure and feature decisions, and ModernFix's own wrapper cache (which sits at a different layer and is left intact). Every block state generated was compared with the unpatched generator.

**Measured.** Per-thread CPU **−56.3 %** and allocation **−59.6 % (1.474 GB → 0.595 GB)** for 64 Overworld base-column queries in three warmed ABBA trials. In one host-confounded trial, 144 requested FULL chunks generated in 70.7 s versus 96.0 s. Equivalence: 2,496,115 native assertions equal, including 2,457,600 block states. This is a measurement of terrain *preparation*; it is not a claim about total world-generation speed.

**Switching it off.** Also honours the legacy property `-Dac.terrain.enabled=false`, which the loader sets when the key is `false`.

---

### vanilla_data_merge_unchanged

**Target:** Minecraft 1.20.1 data commands · **Side:** BOTH · **Since:** 1.0.0 · **Kind:** optimization
**Patched:** `net.minecraft.server.commands.data.DataCommands` (the `merge` sub-command) via `DataCommandsMixin` in `bons_pure_optimizations.mixins.json`; helper [`agentcraft.pure.UnchangedMerge`](https://github.com/dialectikproductions/bons-and-furious/blob/main/src/agentcraft/pure/UnchangedMerge.java)

**What upstream did.** `/data merge <target> <nbt>` serialises the target, **copies its whole NBT tree**, merges the given compound into the copy, compares the result with the original, and either writes it back or throws the "nothing changed" error. Data-pack mods run this command from tick functions to pin a single scalar every tick (Scorched merges `Invulnerable:1b` into every buried sandcrab; Incendium has similar loops), so the full deep copy of an entity's NBT happened dozens or hundreds of times per tick for no change.

**What the patch does.** When the merge payload consists of small scalar values, the patch first compares each of them with the value already present in the serialised tree. If every one already matches, it throws the **original** "nothing changed" exception without copying the tree. Any merge that would change data, or that carries nested or non-scalar payloads, takes the untouched vanilla path.

**What stays the same.** Entity serialisation still happens (the check needs it), depth validation, the exact error type and message, the result of every merge that changes something, selector resolution, function order and cadence. Data-pack files are not touched.

**Measured.** The unchanged-merge phase after serialisation fell from **18,040 → 0 bytes** and **17.287 → 0.085 µs per command**; 20,000 randomised NBT cases and real command outcomes were equal. The Scorched-specific gate on [[Data pack function fixes]] builds on this: with both on, an idle buried sandcrab's script cost fell from 29.8 to 1.4 µs per tick.

---

### frame_pacing

**Target:** Minecraft 1.20.1 client · **Side:** CLIENT · **Since:** 1.0.5 · **Kind:** **timing change** (the one entry on this page that is not a pure equivalence)
**Patched:** `net.minecraft.client.Minecraft.runTick` (placement of the `limitDisplayFPS` call) via `MinecraftPacingMixin` in `bons_pure_pacing.mixins.json`; helper [`bons.pure.pacing.FramePacer`](https://github.com/dialectikproductions/bons-and-furious/blob/main/src/bons/pure/pacing/FramePacer.java)

**What upstream did.** With an FPS cap set, vanilla renders the frame, presents it (`updateDisplay`), and *then* sleeps in the FPS limiter. Because the sleep comes after presentation, any variable tick or render work in the next frame lands on top of a fixed sleep, so the interval between presented frames wobbles by the amount of that variable work.

**What the patch does.** The Mixin runs the same limiter call once **immediately before** the display update and skips the original call afterwards. Spare frame budget is then spent *before* presenting, so variable work is absorbed by the wait instead of shifting the next presentation. It only acts when an FPS cap is set; unlimited FPS bypasses limiting exactly as before.

**What stays the same.** Exactly one limiter call per frame, the effective FPS option, the entity/block-entity/texture/ambient tick counts and every visual setting. Achieved FPS did not change.

**Measured.** At an equal 120 FPS cap: consecutive-interval difference p95 **7.36 → 1.47 ms** (standalone CTM scene) and **7.63 → 1.25 ms** (Fusion scene); swap-interval p99 17.96 → 15.01 ms and 17.46 → 13.69 ms; intervals above 16.67 ms fell from 125 → 69 and 106 → 59 per ~80 s window; achieved FPS unchanged (116.2 / 116.7). These are buffer-swap *return* intervals measured inside the JVM, not OS scan-out timestamps, so they show smoother submission rather than a guaranteed change on screen.

**Switching it off.** Set `frame_pacing=false`, or use the legacy `-Dbons.pure.framePacing=false`. Because this is a behaviour change, it has always had its own switch, even before every other patch got one.
