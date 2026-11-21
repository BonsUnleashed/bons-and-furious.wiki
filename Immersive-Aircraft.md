# Immersive Aircraft

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Immersive Aircraft 1.1.8** (mod id `immersive_aircraft`): after every projectile hit test, its search for nearby vehicles is skipped while the level holds no vehicle at all. It works through [`vanilla_entity_class_count_layer`](Minecraft#vanilla_entity_class_count_layer). Since 1.0.49, on the client, the vehicle health hearts shown while you ride are sent in one draw per texture instead of up to 30 draw calls per frame; this stands aside while ImmediatelyFast batches the HUD itself or Vivecraft's VR is running. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`immersiveaircraft_hud_blit_batch`](#immersiveaircraft_hud_blit_batch) | Immersive Aircraft 1.1.8 | CLIENT | 1.0.49 | opt |
| [`immersiveaircraft_vehicle_trace_gate`](#immersiveaircraft_vehicle_trace_gate) | Immersive Aircraft 1.1.8 | BOTH | 1.0.46 | opt |

---

### immersiveaircraft_vehicle_trace_gate

**Since:** 1.0.46 · **Target:** Immersive Aircraft 1.1.8 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ImmersiveAircraftTraceGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/projectile_gates/ImmersiveAircraftTraceGateMixin.java)

**Immersive Aircraft: projectile hit tests skip the vehicle search while the level has no vehicle.** After every projectile's hit test (each arrow, trident and thrown item every tick) Immersive Aircraft searches 16 blocks around it for its vehicles (6.4% of the server thread in an entity scene with 50 arrows in flight). While the level holds no vehicle at all (Immersive Aircraft's, Immersive Machinery's or Man of Many Planes'), that search can only come back empty and change nothing, so it is skipped. With a vehicle anywhere in the level it runs as before. Requires vanilla_entity_class_count_layer; with that switch off this one changes nothing. -Dbons_and_furious.immersiveaircraftVehicleTraceGate.shadow=true runs the search next to the gate and logs any vehicle it finds (for testing).

**Idea:** ours

**Measured:** offline on the real classes (vanilla's, KnightLib's and Immersive Aircraft's handlers), 300 mobs + 50 arrows: 425 -> 210 ns and 553 -> 409 bytes per hit test; 42,595 checks identical (Ryzen 9 5900X).

---

### immersiveaircraft_hud_blit_batch

**Since:** 1.0.49 · **Target:** Immersive Aircraft 1.1.8 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`AircraftHealthBatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersive_overlays/AircraftHealthBatchMixin.java)

**Immersive Aircraft's vehicle health hearts drawn in one call.** While you ride one of its vehicles, Immersive Aircraft draws the vehicle's health as ten hearts with up to three separate texture draws each, and every one of them is its own upload and draw call: up to 30 per frame from a single texture. With this on, the hearts' quads are collected while the health bar is drawn and sent in one draw per texture, with the same vertices in the same order and the same shader and texture, so the picture is the same. It stands aside while ImmediatelyFast batches the HUD itself and while Vivecraft's VR is running.

**Idea:** Collections Of Optimizations (immersiveaircraft.batchOverlay), idea text only

With Collections Of Optimizations: COO's immersiveaircraft.batchOverlay makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** vertex data written identical bit for bit over 400 heart layouts (6,130 quads, random poses); draw calls 6,130 -> 480 (one per texture run); the time per saved draw call needs the game (Ryzen 9 3900X)
