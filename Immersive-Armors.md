# Immersive Armors

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Immersive Armors 1.6.1** (mod id `immersive_armors`), client-side: the check on every frame for the steampunk chestplate, which shows a clock and a compass on the HUD, compares each armour slot with the chestplate item directly instead of looking every slot's item up in the item registry and building a new id to compare with. The same slots match, so the HUD shows exactly as before. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`immersivearmors_steampunk_item_identity`](#immersivearmors_steampunk_item_identity) | Immersive Armors 1.6.1 | CLIENT | 1.0.49 | opt |

---

### immersivearmors_steampunk_item_identity

**Since:** 1.0.49 · **Target:** Immersive Armors 1.6.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ImmersiveArmorsOverlayMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersive_overlays/ImmersiveArmorsOverlayMixin.java)

**Immersive Armors' steampunk HUD check without registry lookups.** Every frame Immersive Armors checks your four armour slots for its steampunk chestplate (which shows a clock and a compass on the HUD): for each slot it looks the item's id up in the item registry and compares it with a freshly built id, even when you wear none of its armour. With this on the chestplate item is looked up once and each slot is compared with it directly; an id names exactly one registered item, so the same slots match and the HUD shows exactly as before. If the chestplate is not registered, the mod's own check runs unchanged.

**Idea:** Collections Of Optimizations (immersivearmors.leanSteampunkOverlay), idea text only

With Collections Of Optimizations: COO's immersivearmors.leanSteampunkOverlay makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the per-frame check 210.6 -> 8.1 ns and 128 -> 0 bytes (four slots, diamond armour), 216.4 -> 7.6 ns with no armour; the same answer for all 1,255 registered items (Ryzen 9 3900X)
