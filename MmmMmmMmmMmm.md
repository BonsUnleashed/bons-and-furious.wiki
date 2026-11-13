# MmmMmmMmmMmm

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **MmmMmmMmmMmm 1.20-2.0.12** (mod id `dummmmmmy`): animals stop searching for scarecrow dummies to flee from, and monsters for decoy dummies to attack, while their level holds no target dummy; scarecrows and decoys work exactly as before. It works through [`vanilla_goal_class_presence_gate`](Minecraft#vanilla_goal_class_presence_gate). The other two keep damage numbers from throwing errors inside the damage code: the message is built only when the mod's settings say someone gets it (with damage numbers off, the default, nothing is built), and a number for a damage type that another mod creates without registering it is sent in the mod's own "true damage" colour. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`dummmmmmy_damage_number_send_first`](#dummmmmmy_damage_number_send_first) | MmmMmmMmmMmm 1.20-2.0.12 | SERVER | 1.0.49 | fix |
| [`dummmmmmy_inline_damage_type_fallback`](#dummmmmmy_inline_damage_type_fallback) | MmmMmmMmmMmm 1.20-2.0.12 | SERVER | 1.0.49 | fix |
| [`dummmmmmy_scarecrow_presence_gate`](#dummmmmmy_scarecrow_presence_gate) | MmmMmmMmmMmm (dummmmmmy) 1.20-2.0.12 | BOTH | 1.0.49 | opt |

---

### dummmmmmy_scarecrow_presence_gate

**Since:** 1.0.49 · **Target:** MmmMmmMmmMmm (dummmmmmy) 1.20-2.0.12 · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixin:** [`DummmmmmyScarecrowVouchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/DummmmmmyScarecrowVouchMixin.java)

**MmmMmmMmmMmm: animals and monsters stop searching for target dummies while none exist.** MmmMmmMmmMmm gives animals a goal that flees from scarecrow dummies and monsters a goal that attacks decoy dummies; both search around the mob. This switch marks those goals for vanilla_goal_class_presence_gate: while the mob's level holds no target dummy, the searches leave out their entity walk. Scarecrows and decoys work exactly as before.

**Idea:** Collections Of Optimizations (dummmmmmy.scarecrowScanInterval), idea text only

With Collections Of Optimizations: COO's dummmmmmy.scarecrowScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 247 -> 51 ns per avoid check and 413 -> 63 ns per target search with 300 mobs around (Core Ultra 9 285K).

---

### dummmmmmy_damage_number_send_first

**Since:** 1.0.49 · **Target:** MmmMmmMmmMmm 1.20-2.0.12 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`ModEventsSendFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dummmmmmy_c49/ModEventsSendFirstMixin.java)

**MmmMmmMmmMmm builds a damage number message only when it sends one.** MmmMmmMmmMmm builds a damage number message for every hurt of every creature before it looks at its settings, and with damage numbers off (its default) it throws the message away. Building it can crash: a damage type that another mod creates on the fly (not registered) makes it throw an error inside the damage code, and the "players only" modes fail on damage without a source. Fix: the mod now decides first whether anyone gets the number, exactly as its settings say, and builds the message only then; every message that is sent is the same as before.

**Idea:** Collections Of Optimizations (dummmmmmy.skipUnusedDamageNumbers), idea text only

With Collections Of Optimizations: COO's dummmmmmy.skipUnusedDamageNumbers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** with damage numbers off (the default) a hurt costs 3.4 -> 2.0 ns and 3.8 -> 0 B; of 336 test hurts stock threw in 56 (48 unregistered damage types, 8 hits without a source), 36 of them while no number was to be sent: those no longer throw (with both MmmMmmMmmMmm fixes none of the 56 does); Ryzen 9 3900X, median of 9 alternating JVM rounds

---

### dummmmmmy_inline_damage_type_fallback

**Since:** 1.0.49 · **Target:** MmmMmmMmmMmm 1.20-2.0.12 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`DamageMessageEncodeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dummmmmmy_c49/DamageMessageEncodeMixin.java)

**MmmMmmMmmMmm damage numbers accept unregistered damage types.** When a damage number is sent for a damage type that another mod creates on the fly instead of registering it, MmmMmmMmmMmm throws an error inside the damage code. Fix: such a number is sent with the mod's own "true damage" type (the one it already uses for damage without a source), so it shows in that colour; registered damage types are sent exactly as before.

**Idea:** Collections Of Optimizations (dummmmmmy.tolerateUnregisteredDamageTypes), idea text only

With Collections Of Optimizations: COO's dummmmmmy.tolerateUnregisteredDamageTypes makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the 48 hurts with an unregistered damage type in the test set threw in stock and send the true-damage number with the fix, byte for byte the message of a registered true-damage type
