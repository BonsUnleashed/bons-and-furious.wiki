# Projectile Damage Attribute

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Projectile Damage Attribute 3.2.3+1.20.1** (mod id `projectile_damage`), server-side: for every arrow it spawns (three per shot with multishot), the mod no longer puts the shooter's weapon modifiers on again when the shooter already holds every one of them unchanged, which leaves out an attribute recompute, an attribute update packet and, with Apothic Attributes, a pair of value-change events. Any difference re-applies them as before. Because the held modifiers keep their order, a value can differ from the shipped one in its last bit. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`projectiledamage_weapon_modifier_unchanged_skip`](#projectiledamage_weapon_modifier_unchanged_skip) | Projectile Damage 3.2.3+1.20.1 | SERVER | 1.0.49 | opt |

---

### projectiledamage_weapon_modifier_unchanged_skip

**Since:** 1.0.49 · **Target:** Projectile Damage 3.2.3+1.20.1 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`ProjectileDamageReapplyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/attribute_lookup/ProjectileDamageReapplyMixin.java), [`AttributeMapReapplyAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/attribute_lookup/AttributeMapReapplyAccessor.java)

**Projectile Damage no longer re-applies unchanged weapon modifiers per arrow.** For every arrow it spawns, Projectile Damage puts the shooter's weapon modifiers on the shooter again (multishot: three times per shot), although equipping the weapon put them there already. Each re-apply removes and re-adds every modifier, marks the attributes changed, recomputes them, queues an attribute update packet and (with Apothic Attributes) fires a pair of value-change events. When every modifier is already held unchanged (same id, name, amount and operation, not permanent), the re-apply is now left out; any difference runs it as before. Exact variant: re-applying unchanged weapon modifiers no longer marks the attributes changed (no recompute, no update packet, no event pair); the held modifiers stay the same objects in the same order, so the value keeps the summation order it had (the stock re-add can reorder them, which can move the last bit of a value).

**Idea:** Collections Of Optimizations (projectiledamage.skipAppliedWeaponModifiers), idea text only

With Collections Of Optimizations: COO's projectiledamage.skipAppliedWeaponModifiers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** an arrow spawn re-applying 2 unchanged bow modifiers and reading 2 values 292.76 -> 91.30 ns and 192 -> 0 bytes, Ryzen 9 3900X; 20,000 scenarios (37,903 re-applies, 32,410 left out) with the same modifiers after each, one value of the 32,410 different in its last bit only (the kept summation order).
