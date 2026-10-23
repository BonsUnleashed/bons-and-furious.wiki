# Immersive Aircraft

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Immersive Aircraft 1.1.8** (mod id `immersive_aircraft`): after every projectile hit test, its search for nearby vehicles is skipped while the level holds no vehicle at all. It works through [`vanilla_entity_class_count_layer`](Minecraft#vanilla_entity_class_count_layer). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`immersiveaircraft_vehicle_trace_gate`](#immersiveaircraft_vehicle_trace_gate) | Immersive Aircraft 1.1.8 | BOTH | 1.0.46 | opt |

---

### immersiveaircraft_vehicle_trace_gate

**Since:** 1.0.46 · **Target:** Immersive Aircraft 1.1.8 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ImmersiveAircraftTraceGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/projectile_gates/ImmersiveAircraftTraceGateMixin.java)

**Immersive Aircraft: projectile hit tests skip the vehicle search while the level has no vehicle.** After every projectile's hit test (each arrow, trident and thrown item every tick) Immersive Aircraft searches 16 blocks around it for its vehicles (6.4% of the server thread in an entity scene with 50 arrows in flight). While the level holds no vehicle at all (Immersive Aircraft's, Immersive Machinery's or Man of Many Planes'), that search can only come back empty and change nothing, so it is skipped. With a vehicle anywhere in the level it runs as before. Requires vanilla_entity_class_count_layer; with that switch off this one changes nothing. -Dbons_and_furious.immersiveaircraftVehicleTraceGate.shadow=true runs the search next to the gate and logs any vehicle it finds (for testing).

**Idea:** ours

**Measured:** offline on the real classes (vanilla's, KnightLib's and Immersive Aircraft's handlers), 300 mobs + 50 arrows: 425 -> 210 ns and 553 -> 409 bytes per hit test; 42,595 checks identical (Ryzen 9 5900X).
