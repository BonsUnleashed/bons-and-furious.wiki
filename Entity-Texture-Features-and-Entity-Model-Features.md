# Entity Texture Features and Entity Model Features

Two client-side controls, new in 1.0.21, for Traben's **Entity Texture Features 7.1** and **Entity Model Features 3.2.4** (both LGPL-3.0). Both remove work that was redone on every draw although its answer never changes while the game runs.

| Key | Patched | Side | Since | Result |
|---|---|---|---|---|
| [`etf_sprite_texture_id_memo`](#etf_sprite_texture_id_memo) | ETF's hook on `Material.buffer` | CLIENT | 1.0.21 | 134 → 7 ns per call |
| [`emf_block_entity_type_string`](#emf_block_entity_type_string) | `EMFEntityRenderStateViaReference.typeString` | CLIENT | 1.0.21 | 69 → 10 ns per rendered block entity |

Both switches fingerprint the exact 7.1 / 3.2.4 methods (and, for ETF, the mixin they replace); another build is left untouched with one `WARN`.

---

### etf_sprite_texture_id_memo

**Since:** 1.0.21 · **Mixins:** [`SpriteTextureVariantMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/etf/SpriteTextureVariantMixin.java), [`SpriteCoordinateExpanderAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/etf/SpriteCoordinateExpanderAccessor.java) · **Helper:** [`bons.furious.patch.etf.SpriteTextureIds`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/etf/SpriteTextureIds.java)
**Patched:** `net.minecraft.client.resources.model.Material.buffer`, where ETF's `MixinSpriteIdentifier` injects

**What upstream did.** ETF hooks `Material.buffer`, which chests, signs, beds, banners, shields, bells and decorated pots use every frame, to swap in texture variants. On every call the hook derived the sprite's texture id from the sprite name: a string build and a newly validated `ResourceLocation`.

**What the patch does.** While the switch applies, MixinSquared cancels ETF's `MixinSpriteIdentifier` and an identical handler (ETF's code statement for statement, LGPL-3.0, notice retained) takes its place at the same injection point, with the texture id taken from a memo keyed by the sprite name. A name that already ends in `.png` is still returned as itself; an id that fails validation is never remembered, so it fails the same way every time. The variant lookup and render-type swap that follow are ETF's own code, unchanged. On another ETF build the switch is skipped and ETF's own mixin stays in place.

**What stays the same.** The ids (equal, same hash, same string) and everything ETF does with them. In the 1.0.21 client run the memo was checked against ETF's own derivation for all 54,657 sprites of the chest, sign, banner, shield, bed, pot, shulker and block atlases, and `Material` carried only the replacement handler.

**Measured.** 134 → 7 ns per call on the real classes (−95 %). The hook was 0.43 % of the render thread in a storage-heavy client profile, 0.27 % of it constructing ids.

---

### emf_block_entity_type_string

**Since:** 1.0.21 · **Mixin:** [`BlockEntityTypeStringMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/emf/BlockEntityTypeStringMixin.java) · **Helper:** [`bons.furious.patch.emf.TypeStrings`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/emf/TypeStrings.java)
**Patched:** `traben.entity_model_features.models.animation.state.EMFEntityRenderStateViaReference.typeString`

**What upstream did.** EMF looks up the model variation roots of every rendered block entity by a type string, which for block entities it rebuilt every frame as `BlockEntityType.toString()` (class name, `@`, identity hash) and then hashed again as a map key.

**What the patch does.** Redirects that one call to a helper that builds the string once per `BlockEntityType` and returns the same equal string afterwards, but only when the block entity uses EMF's own `BlockEntity` implementation of the method and the type's class keeps `Object`'s `toString`, `hashCode` and `equals` (checked once per class through `MethodHandles`). Entities, and any block entity or type class with its own versions, keep EMF's method. No EMF code is copied.

**What stays the same.** The string, and therefore the map lookups: in the 1.0.21 client run all 376 loaded block entities gave the same string through the patch as through EMF's method, all of them on the fast path.

**Measured.** 69 → 10 ns per rendered block entity; 0.19 % of the render thread in a storage-heavy client profile.
