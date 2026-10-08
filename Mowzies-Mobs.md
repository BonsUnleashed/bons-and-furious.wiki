# Mowzie's Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 171-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Mowzie's Mobs 1.7.3** (mod id `mowziesmobs`): its capabilities are kept on the entity instead of being looked up three times per tick. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mowziesmobs_capability_handles`](#mowziesmobs_capability_handles) | Mowzie's Mobs 1.7.3 | BOTH | 1.0.28 | opt |

---

### mowziesmobs_capability_handles

**Since:** 1.0.28 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CapabilityHandlerLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityHandlerLookupMixin.java), [`CapabilityProviderStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityProviderStateAccessor.java), [`LivingEntityCapabilityHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/LivingEntityCapabilityHandlesMixin.java)

**Mowzie's Mobs capabilities kept on the entity.** Mowzie's Mobs asks every living entity for its frozen, living and ability capabilities three times per tick, and the client again per rendered entity, each time walking the entity's capability providers twice. The first answer is now kept on the entity with the provider set it came from, and handed out while the entity's capabilities are valid, the provider set is the same object and the answer has not been invalidated. That is the very object the walk returns. Anything else asks the entity as before.

**Measured:** 187 -> 14 ns per lookup with 25 capability providers, 18 -> 11 ns with Mowzie's providers first, on real classes; 198,003 checks identical.
