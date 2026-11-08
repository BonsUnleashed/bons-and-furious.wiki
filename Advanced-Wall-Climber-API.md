# Advanced Wall Climber API

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Advanced Wall Climber API 1.0.3 (inside Nyf's Spiders 3.0.2)** (mod id `awcapi`), the climbing library of Nyf's Spiders: wall-climbing mobs gather the collision boxes around them without building a moved copy of every block shape and without reading chunk sections that hold only air. The same boxes come out in the same order. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`awcapi_collision_direct`](#awcapi_collision_direct) | awcapi 1.0.3 (in Nyf's Spiders 3.0.2) | BOTH | 1.0.46 | opt |

---

### awcapi_collision_direct

**Since:** 1.0.46 · **Target:** awcapi 1.0.3 (in Nyf's Spiders 3.0.2) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ClimberComponentDirectWalkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/awcapi_climb/ClimberComponentDirectWalkMixin.java), [`ClimbableViewAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/awcapi_climb/ClimbableViewAccessor.java)

**Advanced Wall Climber API (Nyf's Spiders): collision boxes gathered without moved shapes.** Every wall-climbing mob gathers the collision boxes around it twice per tick through Minecraft's block collision walk, which builds a moved copy of every solid block's shape and reads every cell, even where a chunk section holds only air. The same cells are now visited in the same order with the same rules and calls, and the same boxes are handed on in the same order, without the moved shape copies and without reading all-air sections. Boxes larger than 32 blocks use the original walk. -Dbons_and_furious.awcapiCollisionDirect.shadow=true runs both walks and logs any box that differs (for testing).

**Idea:** ours

**Measured:** offline on the real classes, 50 spiders in a stone box: 5,755 -> 4,007 ns and 9,704 -> 2,196 bytes per gather; on open ground 4,414 -> 2,376 ns; 60,000 checks bit-identical (Ryzen 9 5900X).
