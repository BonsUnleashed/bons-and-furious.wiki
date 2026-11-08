# Domestication Innovation

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Domestication Innovation 1.7.1** (mod id `domesticationinnovation`): for a mob that can never be tamed, the type test behind the tame checks it runs on every living entity each tick is answered once per mob class, instead of searching every interface other mods have added to that class (often 70 or more in a large pack) each time. Pet enchantments, looked up about 20 times per tame mob per tick, are found by comparing their stored names first and are parsed only where that cannot decide. Every mob and pet gets the same answers as before. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`domesticationinnovation_enchant_id_compare`](#domesticationinnovation_enchant_id_compare) | Domestication Innovation 1.7.1 | BOTH | 1.0.49 | opt |
| [`domesticationinnovation_tame_type_memo`](#domesticationinnovation_tame_type_memo) | Domestication Innovation 1.7.1 | BOTH | 1.0.49 | opt |

---

### domesticationinnovation_tame_type_memo

**Since:** 1.0.49 · **Target:** Domestication Innovation 1.7.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TameableUtilsTameTypeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/domesticationinnovation_coo49/TameableUtilsTameTypeMixin.java)

**Domestication Innovation: the "can this mob be tamed?" test is answered per mob type.** Domestication Innovation asks for every living entity on every tick whether it is tamed, could be tamed and who owns it. For a mob that can never be tamed each of those ends in a type test that, in a large pack, has to look through every interface other mods have added to the mob's class (often 70 or more), because Java only remembers successful tests. The switch remembers that answer per mob class (a class's types never change), so the same answer comes back without the search. In a small pack, where that search is shorter than the lookup, Domestication Innovation's own test keeps running (the switch counts the interfaces once and decides). Same answers for every mob. None of Domestication Innovation's code is copied.

**Idea:** Collections Of Optimizations (domesticationinnovation.skipImpossibleTamedCheck), idea text only

With Collections Of Optimizations: COO's domesticationinnovation.skipImpossibleTamedCheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class against the untransformed one, 140 mob classes x 4 methods identical. 16 mob classes in turn with 66-82 interfaces: 46.6 -> 7.6 ns per check, 126-142: 56.3 -> 5.9 ns, 206-222: 85.4 -> 6.7 ns; below the switch's threshold (fewer than 56 interfaces) the original test runs, about 1 ns slower per check through the switch (Ryzen 9 3900X, Ryzen 9 3900X, interleaved medians). This pack's living entities carry about 75 (server) and 85 (client) interfaces.

---

### domesticationinnovation_enchant_id_compare

**Since:** 1.0.49 · **Target:** Domestication Innovation 1.7.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TameableUtilsEnchantIdMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/domesticationinnovation_coo49/TameableUtilsEnchantIdMixin.java)

**Domestication Innovation: pet enchantments are found by comparing their names.** Domestication Innovation looks up a pet's enchantments about 20 times per tame mob per tick (and again for every pet drawn), and for every stored enchantment it turns the stored text into a resource name before comparing. The switch compares the stored text with the enchantment's own name first and only parses where that cannot decide (a name without a namespace, unusual characters), so every lookup finds the same enchantment and level. None of Domestication Innovation's code is copied.

**Idea:** Collections Of Optimizations (domesticationinnovation.fastEnchantLookup), idea text only

With Collections Of Optimizations: COO's domesticationinnovation.fastEnchantLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline, 12,714 (stored entry, enchantment) decisions identical to the original's parse and compare; one stored entry against a key 96.9 ns and 138 bytes -> 32.0 ns and 0 bytes (Ryzen 9 3900X, Ryzen 9 3900X, interleaved medians).
