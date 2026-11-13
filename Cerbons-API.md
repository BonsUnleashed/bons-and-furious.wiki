# Cerbon's API

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Cerbons API 1.1.0** (mod id `cerbons_api`): its hooks on every entity's bounding box, the most called entity method, and on its position decide from an entity kind worked out once per entity, instead of asking on every call whether the entity is a multipart entity. Mob classes with many interfaces (a large pack adds dozens) answer that question only after looking through their whole interface list. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cerbonsapi_multipart_hooks_lean`](#cerbonsapi_multipart_hooks_lean) | Cerbon's API 1.1.0 | BOTH | 1.0.49 | opt |

---

### cerbonsapi_multipart_hooks_lean

**Since:** 1.0.49 · **Target:** Cerbon's API 1.1.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EntityMultipartHooksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cerbonsapi_mop49/EntityMultipartHooksMixin.java)

**Cerbon's API entity hooks decide from a kept entity kind.** Cerbon's API hooks Entity.getBoundingBox, the most called entity method, and Entity.setPosRaw for every entity of the game, to hand out a compound box for its multipart entities and to tell multipart-aware entities they moved. On every call its hook asks the entity whether it is a multipart entity, an interface test that a mob class with many interfaces (a large pack adds dozens) answers "no" only after looking through its interface list. With this switch Cerbon's hooks are left out and the same two calls are made from the entity's kind, worked out once per entity with the same tests (an entity's class never changes). Exact variant: the entity's kind is kept in the entity instead of being tested on every call.

**Idea:** Collections Of Optimizations (an always-on change of the same hooks, known by name only), idea text only; the kept kind: ours

With Collections Of Optimizations: COO's MixinEntityMultipartHooks makes the same change; whenever COO's own mixin plugin applies it this switch steps aside, otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 3,000 entities of 12 classes (plain, multipart, multipart-aware), 9,663 box calls and 3,266 move notices: the same answers and calls as Cerbon's own hooks; one box call on a plain entity 4.1 -> 3.5 ns, with 40 more interfaces on its class 12.2 -> 3.6 ns, and 41.7 -> 39.9 ns when other code tests another interface of the same entity between the calls (five interleaved runs of each, Ryzen 9 3900X).
