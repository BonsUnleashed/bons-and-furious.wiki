# Botania

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Botania 1.20.1-456** (mod id `botania`): the loonium capability it asks living entities for is kept on the entity instead of walking the entity's capability providers each time. It works through [`forge_capability_handle_layer`](Forge#forge_capability_handle_layer). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`botania_capability_handles`](#botania_capability_handles) | Botania 1.20.1-456 | BOTH | 1.0.46 | opt |

---

### botania_capability_handles

**Since:** 1.0.46 · **Target:** Botania 1.20.1-456 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BotaniaLooniumHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/BotaniaLooniumHandlesMixin.java)

**Botania: the loonium capability is kept on the entity.** Botania asks living entities for its loonium-drop capability from its tick and drop handlers, each time walking the entity's capability providers. The first answer is now kept on the entity (forge_capability_handle_layer) and handed out while it is the same answer, as for spawn_capability_handles; an entity without it (anything but mobs) is remembered as such. Mod entities with their own getCapability ask the entity as before. Requires forge_capability_handle_layer. -Dbons_and_furious.botaniaCapabilityHandles.shadow=true checks every answer against a real lookup (for testing).

**Idea:** ours

**Measured:** see spawn_capability_handles (one benchmark for the three switches).
