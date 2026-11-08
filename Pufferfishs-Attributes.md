# Pufferfish's Attributes

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Pufferfish's Attributes 0.8.2** (mod id `puffish_attributes`): when none of the attributes a hook reads has a modifier, the mod's hooks (stealth range, movement and mining speed, jumps, falls, healing, damage) run only the clamping walk instead of four walks over the entity's attributes, with exactly the same values. It is a trade-off that ships switched off: hooks of entities without a modifier run faster, but a stealth check of a target that has a modifier runs slightly slower. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`puffish_attributes_empty_modifier_fast_path`](#puffish_attributes_empty_modifier_fast_path) | Pufferfish's Attributes 0.8.2 | BOTH | 1.0.49 | change |

---

### puffish_attributes_empty_modifier_fast_path

**Since:** 1.0.49 · **Target:** Pufferfish's Attributes 0.8.2 · **Side:** BOTH · **Kind:** change

**Mixins:** [`PuffishModificationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/puffishattributes_coo49/PuffishModificationMixin.java), [`PuffishModifierMapAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/puffishattributes_coo49/PuffishModifierMapAccessor.java)

**Pufferfish's Attributes: no modifier walk when nothing modifies the attribute.** Each of the mod's hooks (the stealth range of every target check, movement and mining speed, jumps, falls, healing, damage) builds a list of the entity's attributes and walks it four times, once per modifier kind and once to clamp the value, also for entities that lack the attribute or carry no modifier for it. When no listed attribute has a modifier, only the clamping walk now runs, which gives the same value the four walks give.

**Trade-off** (off by default): the values stay exactly the same, but the speed goes both ways: the hooks of entities without a modifier run 1.06 to 1.37 times as fast, while a stealth check of a target that has a modifier runs 0.963 times as fast (a six-attribute damage hook with one modifier stays even).

**Idea:** Collections Of Optimizations (puffishattributes.skipEmptyModifiers), idea text only

With Collections Of Optimizations: COO's puffishattributes.skipEmptyModifiers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Pufferfish's Attributes' own modification code with its attribute mixins (Ryzen 9 3900X): 40,000 twin modifications (entities with and without the mod's attributes, 0 to 3 modifiers of each kind, values including NaN and infinities, all four apply forms) gave the same results bit for bit and the same exceptions; against the stock class as the mod's jar ships it, each path in its own JVM: a stealth check 29.9 -> 28.3 ns for a target without the attribute, 31.4 -> 29.3 ns without a modifier, 54.9 -> 56.8 ns with one; a six-attribute damage hook 136.8 -> 99.8 ns for an entity without the attributes, 111.5 -> 101.1 ns without a modifier, 175.0 -> 174.9 ns with one.

**Ships switched off.** Set the key to `true` to use it.
