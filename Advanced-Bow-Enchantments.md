# Advanced Bow Enchantments

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Advanced Bow Enchantments 1.2.0** (mod id `bowenchants`), both gameplay fixes that ship switched off: Fast Draw and other mods' draw speed attributes speed up only bows and crossbows, so eating, drinking, blocking with a shield and other item uses in the main hand take their normal time again. Enhanced Power is applied once, when an arrow is shot, not again each time the arrow is reloaded with its chunk or goes through a portal, and other projectiles such as spells and fireballs get it only while their owner draws the bow. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`bowenchants_draw_speed_bows_only`](#bowenchants_draw_speed_bows_only) | Advanced Bow Enchantments 1.2.0 | BOTH | 1.0.49 | change |
| [`bowenchants_strict_enhanced_power`](#bowenchants_strict_enhanced_power) | Advanced Bow Enchantments 1.2.0 | SERVER | 1.0.49 | change |

---

### bowenchants_draw_speed_bows_only

**Since:** 1.0.49 · **Target:** Advanced Bow Enchantments 1.2.0 · **Side:** BOTH · **Kind:** change

**Mixin:** [`BowDrawSpeedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bowenchants_coo49/BowDrawSpeedMixin.java)

**Advanced Bow Enchantments' draw speed only speeds up bows and crossbows.** Advanced Bow Enchantments speeds up every item use in the main hand by its Fast Draw enchantments and by the draw speed attributes of other mods (Too Many Bows, Apothic Attributes), not only drawing a bow.

**Gameplay fix** (off by default): eating, drinking, blocking with a shield, the spyglass, horns and every other item that is not drawn like a bow or a crossbow take their normal time again; bows and crossbows are sped up exactly as before.

**Idea:** Collections Of Optimizations (bowenchants.drawSpeedBowsOnly), idea text only

With Collections Of Optimizations: COO's bowenchants.drawSpeedBowsOnly makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Advanced Bow Enchantments' real handler, 20,000 random uses (bows, crossbows, food, potions, shields, spyglass, horn, trident; Fast Draw levels and draw-speed attributes): bows and crossbows get the shipped duration bit for bit; the 16,354 other uses keep their own duration (the shipped code shortened 6,466 of them).

**Ships switched off.** Set the key to `true` to use it.

---

### bowenchants_strict_enhanced_power

**Since:** 1.0.49 · **Target:** Advanced Bow Enchantments 1.2.0 · **Side:** SERVER · **Kind:** change

**Mixin:** [`BowEnhancedPowerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bowenchants_coo49/BowEnhancedPowerMixin.java)

**Advanced Bow Enchantments' Enhanced Power is applied once per shot, to what the bow fires.** Advanced Bow Enchantments multiplies an arrow's damage by the owner's Enhanced Power each time the arrow enters a world, so an arrow that is unloaded with its chunk and loaded again, or goes through a portal, hits harder every time, and it boosts any projectile (spells, fireballs, thrown items) made while the owner merely holds the enchanted bow.

**Gameplay fix** (off by default): an arrow gets its Enhanced Power bonus once, when it is shot; other projectiles only get it when the owner is drawing that bow as they are fired. Arrows shot from the bow hit exactly as before.

**Idea:** Collections Of Optimizations (bowenchants.strictEnhancedPower), idea text only

With Collections Of Optimizations: COO's bowenchants.strictEnhancedPower makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler, 20,000 shots (arrows, fireballs, snowballs; drawing and merely holding owners; chunk reloads and portal copies): every first join identical to the shipped one; the shipped code multiplied again on 6,445 reloads and 3,151 portal copies and boosted 3,211 projectiles of owners not drawing the bow, the switch none.

**Ships switched off.** Set the key to `true` to use it.
