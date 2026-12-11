# Pick Up Notifier

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Pick Up Notifier 8.0.0** (mod id `pickupnotifier`), client-side: a pick-up entry that is not fading is drawn straight onto the screen, which skips clearing a window-sized offscreen image and copying it back over the whole window for that entry on every frame; fading entries keep the offscreen image. It is a trade-off that ships switched off: see-through parts of a sprite (stained glass, ice, honey, slime) look as they do in the inventory instead of darker, and a sprite that overlaps another part of the HUD may be layered differently. Solid items and the experience orb look the same. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`pickupnotifier_opaque_sprite_direct`](#pickupnotifier_opaque_sprite_direct) | Pick Up Notifier 8.0.0 | CLIENT | 1.0.49 | change |

---

### pickupnotifier_opaque_sprite_direct

**Since:** 1.0.49 · **Target:** Pick Up Notifier 8.0.0 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`ItemSpriteDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pickupnotifier_c49/ItemSpriteDirectMixin.java), [`ExperienceSpriteDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pickupnotifier_c49/ExperienceSpriteDirectMixin.java)

**Pick Up Notifier draws full-opacity sprites directly.** For every visible pick-up entry, every frame, Pick Up Notifier clears a window-sized offscreen image, draws the item or experience orb into it and then copies the whole window back onto the screen, so that fading entries fade as a whole. For an entry that is not fading, the sprite is now drawn straight onto the screen and both full-window steps are skipped; fading entries keep the offscreen image.

**Trade-off** (off by default): see-through parts of a pick-up sprite (stained glass, ice, honey, slime) look as they do in the inventory instead of darker, and a sprite that overlaps another part of the HUD may be layered differently. Solid items and the experience orb look the same.

**Idea:** Collections Of Optimizations (pickupnotifier.skipOpaqueSpriteBuffer), idea text only

With Collections Of Optimizations: COO's pickupnotifier.skipOpaqueSpriteBuffer makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (the processor side; the pixels and the graphics card time need the game) 4,000 pick-up sprites drew the same items, counts and orbs in the same places; each of the 2,005 at full opacity skipped one window-sized clear and one full-window copy, the 1,995 fading ones kept both.

**Ships switched off.** Set the key to `true` to use it.
