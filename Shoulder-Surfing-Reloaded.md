# Shoulder Surfing Reloaded

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Shoulder Surfing Reloaded 5.2.0** (mod id `shouldersurfing`), all client-side: the third-person camera traces only the steps of its arm that pass near a block it could hit, instead of 129 short traces every frame; the two crosshair picks it makes every frame for its obstruction indicator are skipped while nothing shows their result (with the default settings, whenever you are not aiming); and each configured item, entity and block expression is compiled once instead of at every check. The camera, the crosshair and every check give the same results; the crosshair and expression switches also cover Shoulder Surfing 5.0.11. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`shouldersurfing_camera_sweep_prefilter`](#shouldersurfing_camera_sweep_prefilter) | Shoulder Surfing Reloaded 5.2.0 | CLIENT | 1.0.49 | opt |
| [`shouldersurfing_idle_crosshair_pick_skip`](#shouldersurfing_idle_crosshair_pick_skip) | Shoulder Surfing Reloaded 5.2.0 | CLIENT | 1.0.49 | opt |
| [`shouldersurfing_item_pattern_memo`](#shouldersurfing_item_pattern_memo) | Shoulder Surfing Reloaded 5.2.0 | CLIENT | 1.0.49 | opt |

---

### shouldersurfing_camera_sweep_prefilter

**Since:** 1.0.49 · **Target:** Shoulder Surfing Reloaded 5.2.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`DynamicOffsetsPrescanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shouldersurfing_c49/DynamicOffsetsPrescanMixin.java)

**Shoulder Surfing's camera sweep traces only where a block can be hit.** With dynamic offsets on (Shoulder Surfing's default) the third-person camera traces one short segment every 1/32 block along its arm, every frame: 129 block traces for the default 4-block arm. One pass over the blocks around the swept region now finds the blocks the camera could hit (a collision shape for the player, not exempted by Shoulder Surfing's own rules). With none, the camera keeps its full offset without tracing, which is the answer the traces give; otherwise only the steps whose segment passes near such a block are traced. Where that pass does not pay off (the camera deep among blocks) the next frames trace as before without it, then it tries again. The camera position is the same in every case. Shoulder Surfing 5.0.11, which traces differently, is left as it is.

**Idea:** Collections Of Optimizations (shouldersurfing.cameraSweepStep), idea text only

With Collections Of Optimizations: COO's shouldersurfing.cameraSweepStep makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the camera per frame in the open 13.7 -> 0.5 us, among trees 20.2 -> 2.4 us, a wall behind 18.1 -> 9.7 us, in a cave 27.6 -> 21.2 us, deep among blocks 17.3 -> 14.2 us, blocks right beside the camera 14.3 -> 6.4 us.

---

### shouldersurfing_idle_crosshair_pick_skip

**Since:** 1.0.49 · **Target:** Shoulder Surfing Reloaded 5.2.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CrosshairPickSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shouldersurfing_c49/CrosshairPickSkipMixin.java)

**Shoulder Surfing skips crosshair picks it cannot show.** In third person Shoulder Surfing picks the crosshair target twice every frame (a block trace and an entity scan, then an obstruction trace) to place its obstruction indicator. With a static crosshair and the indicator disabled, or shown only while aiming when the player is not aiming (Shoulder Surfing's defaults), nothing reads that result, so the picks are skipped in exactly those states. The crosshair, the indicator and every pick the game itself makes are unchanged. Shoulder Surfing 5.0.11 has the same code and is covered too.

**Idea:** Collections Of Optimizations (shouldersurfing.skipIdleCrosshairPick), idea text only

With Collections Of Optimizations: COO's shouldersurfing.skipIdleCrosshairPick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a third-person frame while not aiming 30.1 -> 0.04 us; while aiming (the picks still run) 31.6 -> 28.5 us.

---

### shouldersurfing_item_pattern_memo

**Since:** 1.0.49 · **Target:** Shoulder Surfing Reloaded 5.2.0 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`UtilPatternMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shouldersurfing_c49/UtilPatternMemoMixin.java), [`AimStatePatternMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shouldersurfing_c49/AimStatePatternMemoMixin.java)

**Shoulder Surfing compiles each item expression once.** Shoulder Surfing turns every configured item, entity and block expression into a regular expression again each time it checks one: the adaptive crosshair test per held item per tick, the pick filter per entity and the camera's non-collidable block list per block. The compiled form of each expression is now kept and reused (once 1,024 are kept, further ones are compiled as before); an expression that is not a valid regular expression still falls back to an exact name match, as before. Every check gives the same answer. Shoulder Surfing 5.0.11 is covered too.

**Idea:** Collections Of Optimizations (shouldersurfing.memoAdaptiveItemPatterns), idea text only

**Measured:** one expression check 305 -> 68 ns, the adaptive crosshair check per tick 2.46 -> 0.63 us; past 1,024 kept expressions 712 -> 667 ns.
