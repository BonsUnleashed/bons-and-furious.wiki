# Clanging Howl

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Clanging Howl 1.0.4** (mod id `clanginghowl`): its capability is answered from the entity, without walking the entity's capability providers and without building a spare object each time. It works through [`forge_capability_handle_layer`](Forge#forge_capability_handle_layer). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`clanginghowl_capability_handles`](#clanginghowl_capability_handles) | Clanging Howl 1.0.4 | BOTH | 1.0.46 | opt |

---

### clanginghowl_capability_handles

**Since:** 1.0.46 · **Target:** Clanging Howl 1.0.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CHCapHelperValueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/CHCapHelperValueMixin.java)

**Clanging Howl: its capability is answered from the entity, without building a spare one.** Clanging Howl asks every living entity for its capability several times per tick; each ask walks the entity's capability providers, builds a new wrapper for the answer and a spare default object that is thrown away whenever the capability is there. The answer is now kept on the entity (forge_capability_handle_layer) and returned while the entity's capabilities are valid and its provider set is the same object; the same object as before (Clanging Howl's own data), with nothing built. When the capability is not there, Clanging Howl's own code runs as before. Requires forge_capability_handle_layer. -Dbons_and_furious.clanginghowlCapabilityHandles.shadow=true checks every answer against Clanging Howl's own lookup (for testing).

**Idea:** ours

**Measured:** see spawn_capability_handles (one benchmark for the three switches).
