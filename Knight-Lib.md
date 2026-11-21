# Knight Lib

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Knight Lib 2.0.3** (mod id `knightlib`), client-side: the crosshair pick skips its walk over every entity while the level holds no entity with bone hitboxes. It works through [`vanilla_entity_class_count_layer`](Minecraft#vanilla_entity_class_count_layer). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`knightlib_bone_hitbox_gate`](#knightlib_bone_hitbox_gate) | KnightLib 2.0.3 | CLIENT | 1.0.46 | opt |

---

### knightlib_bone_hitbox_gate

**Since:** 1.0.46 · **Target:** KnightLib 2.0.3 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`KnightLibPickGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/projectile_gates/KnightLibPickGateMixin.java), [`AbstractClientPlayerInfoAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/projectile_gates/AbstractClientPlayerInfoAccessor.java)

**KnightLib: the crosshair pick skips its bone-hitbox loop while the level has no bone-hitbox entity.** Every frame KnightLib walks every entity of the client level to find entities with bone hitboxes for the crosshair. While the level holds none (and every player's tab-list entry is known), that loop can find nothing and change nothing, so it is skipped. With such an entity anywhere in the level it runs as before. Requires vanilla_entity_class_count_layer; with that switch off this one changes nothing. -Dbons_and_furious.knightlibBoneHitboxGate.shadow=true runs the loop next to the gate and logs any bone-hitbox entity it finds (for testing).

**Idea:** ours

**Measured:** offline on the real classes, 300 client entities: 575 -> 13 ns and 80 -> 24 bytes per frame; 7,210 checks identical (Ryzen 9 5900X).
