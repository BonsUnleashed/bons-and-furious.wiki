# Saint's Dragons

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Saint's Dragons 0.9.88 (also 0.9.85 for one control)** (mod id `saintsdragons`), all client-side: the camera-shake search walks no entity sections while no shaking creature exists, and the skyfall screen effect skips its loop over every entity while no Ignivorus exists. One is a trade-off that ships switched off: the riding HUD is drawn once per frame instead of after every HUD layer (about twenty times a frame), so its translucent parts show their own transparency instead of stacking nearly opaque, and the ride health bar eases to a new value over about half a second. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`saintsdragons_ride_hud_once_per_frame`](#saintsdragons_ride_hud_once_per_frame) | Saint's Dragons 0.9.88 (0.9.85 the same) | CLIENT | 1.0.49 | change |
| [`saintsdragons_shake_scan_presence_gate`](#saintsdragons_shake_scan_presence_gate) | Saint's Dragons 0.9.88 | CLIENT | 1.0.49 | opt |
| [`saintsdragons_skyfall_scan_presence_gate`](#saintsdragons_skyfall_scan_presence_gate) | Saint's Dragons 0.9.88 | CLIENT | 1.0.49 | opt |

---

### saintsdragons_ride_hud_once_per_frame

**Since:** 1.0.49 · **Target:** Saint's Dragons 0.9.88 (0.9.85 the same) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`DragonHudOncePerFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/saintsdragons_coo49/DragonHudOncePerFrameMixin.java)

**Saint's Dragons: the riding HUD is drawn once per frame.** Saint's Dragons draws its riding HUD (the ride health bar, the melee mode toast and the Ignivorus, Raevyx and Volitans breath and charge meters) from a listener that runs after every HUD layer of the frame, about twenty times a frame in vanilla and more with mods that add HUD layers, instead of once. With the switch that part runs once per frame, right after the last HUD layer; the listener's hotbar parts are unchanged.

**Trade-off** (off by default): the translucent parts (the toast's background, fading meters, charge levels) show their own transparency instead of being stacked nearly opaque; the ride health bar eases to a new value over about half a second instead of almost at once; the HUD is drawn after the frame's last HUD layer instead of among them. If the frame listener cannot be registered, nothing changes.

**Idea:** Collections Of Optimizations (saintsdragons.drawHudOncePerFrame), idea text only

With Collections Of Optimizations: COO's saintsdragons.drawHudOncePerFrame makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real listener with recording stand-ins for its six HUD parts, 6,000 frames of 12 to 25 layers in six case classes (no player, riding a pig, riding a dragon or an Ignivorus with the HUD hidden or shown): switch off = one copy of the draw calls per layer, on = exactly one copy per frame with the same arguments, in every frame; HUD part calls 295,898 -> 16,002 (49.3 -> 2.7 per frame). The frame time this saves needs a client with a GPU and was not measured.

**Ships switched off.** Set the key to `true` to use it.

---

### saintsdragons_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** Saint's Dragons 0.9.88 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SaintsDragonsShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/SaintsDragonsShakeGateMixin.java)

**Saint's Dragons: the camera-shake search walks no entity sections while no shaking creature exists.** Every frame Saint's Dragons checks every mob within 64 blocks of the camera for creatures that shake the screen. vanilla_entity_class_count_layer now counts those creatures; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera and its random shake offsets are exactly as before.

**Idea:** Collections Of Optimizations (saintsdragons.cacheShakeScan), idea text only

With Collections Of Optimizations: COO's saintsdragons.cacheShakeScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 5,333 ns and 5,040 bytes per frame with 300 mobs around, 24 ns and 72 bytes with the switch (Core Ultra 9 285K).

---

### saintsdragons_skyfall_scan_presence_gate

**Since:** 1.0.49 · **Target:** Saint's Dragons 0.9.88 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SaintsDragonsSkyfallGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/SaintsDragonsSkyfallGateMixin.java)

**Saint's Dragons: the skyfall screen effect skips its loop over every entity while no Ignivorus exists.** Two to three times per frame the skyfall screen effect loops over every entity the client draws, looking for an Ignivorus. vanilla_entity_class_count_layer now counts them; while the level holds none, the loop gets an empty list and the effect returns the same "no effect" values as after the full loop.

**Idea:** Collections Of Optimizations (saintsdragons.cacheSkyfallScan), idea text only

With Collections Of Optimizations: COO's saintsdragons.cacheSkyfallScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 4,817 ns per call with 300 mobs around, 8 ns with the switch (Core Ultra 9 285K); 720 calls compared offline, the same values every time.
