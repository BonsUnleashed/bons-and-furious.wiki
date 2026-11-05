# Enigmatic Delicacy

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Enigmatic Delicacy 1.0.1** (mod id `enigmaticdelicacy`): its tick handler reads the Slicing number from every living entity's saved data on every tick, and asking for that data makes Forge create an empty ForgeData compound that the entity then keeps in memory and in its save. With the switch an entity without saved data is answered 0 at once, which is what the empty compound answers, so every modifier stays the same and entities that nothing else writes to no longer carry an empty ForgeData compound. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`enigmaticdelicacy_unset_persistent_data_skip`](#enigmaticdelicacy_unset_persistent_data_skip) | Enigmatic Delicacy 1.0.1 | BOTH | 1.0.49 | opt |

---

### enigmaticdelicacy_unset_persistent_data_skip

**Since:** 1.0.49 · **Target:** Enigmatic Delicacy 1.0.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EdSlicingPeekMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticdelicacy_coo49/EdSlicingPeekMixin.java)

**Enigmatic Delicacy: the Slicing check reads saved data without creating it.** Enigmatic Delicacy's tick handler reads the Slicing number from the saved data of every living entity on every tick. Forge creates an empty saved-data compound the first time any mod asks for it, so every living entity keeps one in memory and in its save. With the switch the handler reads the entity's compound when it exists and answers 0 straight away when it does not, which is what an empty compound answers. Exact variant: a living entity that nothing else writes saved data to no longer gets an empty ForgeData compound in memory and in its save; every value the handler reads, and so every modifier it applies, is the same.

**Idea:** Collections Of Optimizations (enigmaticdelicacy.skipUnsetPersistentData), idea text only

With Collections Of Optimizations: COO's enigmaticdelicacy.skipUnsetPersistentData makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler, twin entities: 6,000 random cases (no saved data, an empty compound, other keys, Slicing 0, below 0 and above 0) gave the same attributes and saved values in every one; 983 empty compounds only the original created; the handler per entity 15.56 ns -> 14.92 ns against the original's steady state, where every entity already holds its empty compound (Ryzen 9 3900X, interleaved medians).
