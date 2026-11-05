# Balm

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Balm 7.3.44** (mod id `balm`): a config read of a Balm mod (Waystones makes two per waystone per frame) works out the config's identifier once per config class and asks the config map directly, instead of rebuilding the identifier and a callback on every read. On the client, Balm's dynamic block models, such as Cooking for Blockheads' ovens, sinks and counters, reuse each block state's text key instead of building it on every quad request. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`balm_config_identifier_memo`](#balm_config_identifier_memo) | Balm 7.3.44 | BOTH | 1.0.49 | opt |
| [`balm_dynamic_model_state_key`](#balm_dynamic_model_state_key) | Balm 7.3.44 | CLIENT | 1.0.49 | opt |

---

### balm_config_identifier_memo

**Since:** 1.0.49 · **Target:** Balm 7.3.44 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BalmConfigIdentifierMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/balm_c49/BalmConfigIdentifierMixin.java)

**Balm config reads skip the identifier rebuild.** Every config read of a Balm mod (Waystones, for example, twice per waystone per frame) first works out the config's identifier again (two annotation lookups and a new, validated identifier), builds a callback, and only then finds the config in the map that already holds it. The identifier is now worked out once per config class and the map is asked directly; only when it holds nothing does Balm's own code run. Every read returns the same config object.

**Idea:** Collections Of Optimizations (balm.cacheConfigIdentifier), idea text only

With Collections Of Optimizations: COO's balm.cacheConfigIdentifier makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Balm 7.3.44 (Core Ultra 9 285K): present, replaced, removed, cleared and unannotated configs gave the same object (or the same exception) with the switch on and off, 24,152 checks; a config read 45.2 -> 11.7 ns and 48 -> under 1 byte.

---

### balm_dynamic_model_state_key

**Since:** 1.0.49 · **Target:** Balm 7.3.44 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BalmDynamicModelKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/balm_c49/BalmDynamicModelKeyMixin.java)

**Balm's dynamic models reuse each block state's cache key.** Balm's dynamic block models (Cooking for Blockheads' ovens, sinks and counters) turn the block state into text on every quad request to find the right baked model. The text of each block state is now remembered and reused; it is the same text, so the same baked model is found.

**Idea:** Collections Of Optimizations (balm.memoDynamicModelKeys), idea text only

**Measured:** offline on Balm 7.3.44 (Core Ultra 9 285K): the same baked model for every state; a quad request that finds its model 437 -> 39 ns and 1,298 -> 0 bytes.
