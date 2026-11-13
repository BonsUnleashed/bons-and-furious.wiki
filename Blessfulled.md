# Blessfulled

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Blessfulled 0.6** (mod id `blessfulled`), both client-side: GeckoLib mobs that were not hurt recently get no red hurt overlay, which stops a render-thread crash with the "only by player" setting and, with the default setting, an invisible second draw of every such mob on every frame. The overlay is also skipped while it is too faint for the game's shader to show, where Blessfulled kept drawing the whole mob model a second time until two seconds after the hit. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`blessfulled_geckolib_overlay_null_source`](#blessfulled_geckolib_overlay_null_source) | Blessfulled 0.6 | CLIENT | 1.0.49 | fix |
| [`blessfulled_invisible_overlay_skip`](#blessfulled_invisible_overlay_skip) | Blessfulled 0.6 | CLIENT | 1.0.49 | opt |

---

### blessfulled_geckolib_overlay_null_source

**Since:** 1.0.49 · **Target:** Blessfulled 0.6 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`FrostboundGeoLayerNullSourceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/blessfulled_c49/FrostboundGeoLayerNullSourceMixin.java)

**Blessfulled's GeckoLib hurt overlay handles mobs that were not hurt recently.** Blessfulled draws a fading red overlay over a mob after a hit. For GeckoLib mobs it does not check whether the mob was hurt at all: with its "only by player" setting that crashes the render thread for every GeckoLib mob that was not hurt recently, and with the default setting it draws every such mob a second time every frame, fully transparent. Fix: a GeckoLib mob without a recent hit gets no overlay when the setting is "only by player" (no crash) or when the overlay would be invisible; everything that was visible before is drawn exactly as before.

**Idea:** Collections Of Optimizations (blessfulled.fixGeckolibHurtOverlay), idea text only

With Collections Of Optimizations: COO's blessfulled.fixGeckolibHurtOverlay makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** of 264 test cases stock crashed in 22 (GeckoLib mobs without a recent hit, "only by player"); the fix removes those 22 crashes and the 4 invisible overlays of GeckoLib mobs without a hit, and draws every visible overlay as before

---

### blessfulled_invisible_overlay_skip

**Since:** 1.0.49 · **Target:** Blessfulled 0.6 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`FrostboundGeoLayerInvisibleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/blessfulled_c49/FrostboundGeoLayerInvisibleMixin.java), [`HurtOverlayTriggersInvisibleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/blessfulled_c49/HurtOverlayTriggersInvisibleMixin.java)

**Blessfulled's hurt overlay is not drawn while it is invisible.** Blessfulled's hurt overlay fades out over the half second after a hit but keeps drawing the whole mob model a second time until the hit is 2 seconds old, for most of that time at an opacity the game's shader throws away (below 10 percent). The overlay is now skipped while it is that faint. Exact variant: frames are identical with the game's own shaders; a shader pack that keeps fragments below 10 percent opacity no longer receives this invisible second copy of the mob.

**Idea:** Collections Of Optimizations (blessfulled.skipInvisibleHurtOverlay), idea text only

With Collections Of Optimizations: COO's blessfulled.skipInvisibleHurtOverlay makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** an invisible overlay 1,472.5 ns -> 4.2 ns per mob and frame (a whole pig model, 168 vertices, no longer drawn a second time); a visible overlay unchanged (1,490.9 -> 1,475.9 ns); Ryzen 9 3900X, median of 9 alternating JVM rounds
