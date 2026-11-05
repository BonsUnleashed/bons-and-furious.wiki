# Mekanism: Weapons

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Mekanism: Weapons 4.2.1 (also 3.0 for one control)** (mod id `mekaweapons`). Two are fixes for the Meka-Gun: firing it no longer stops a dedicated server, because its laser sound now plays on the client only (single player no longer hears it twice), and your game leaves each shot's hit search to the server, so a mob no longer flickers with fire on your screen until the server's state arrives. Two are gameplay fixes that ship switched off: a Meka-Bow drawn in the off hand gives its arrows its own gravity, pickup and damage modules instead of those of the item in the main hand, and the Meka-Tana hits everything around its target only on a fully charged swing, as a vanilla sword does, instead of on every click. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mekaweapons_bow_offhand_arrow`](#mekaweapons_bow_offhand_arrow) | Mekanism Weapons 3.0 and 4.2.1 | BOTH | 1.0.49 | change |
| [`mekaweapons_gun_laser_server_only`](#mekaweapons_gun_laser_server_only) | Mekanism Weapons 4.2.1 | BOTH | 1.0.49 | fix |
| [`mekaweapons_gun_sound_client_only`](#mekaweapons_gun_sound_client_only) | Mekanism Weapons 4.2.1 | BOTH | 1.0.49 | fix |
| [`mekaweapons_tana_sweep_full_swing`](#mekaweapons_tana_sweep_full_swing) | Mekanism Weapons 4.2.1 | SERVER | 1.0.49 | change |

---

### mekaweapons_gun_sound_client_only

**Since:** 1.0.49 · **Target:** Mekanism Weapons 4.2.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`MekaGunSidesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mekaweapons_coo49/MekaGunSidesMixin.java)

**Mekanism Weapons: the Meka-Gun no longer crashes a dedicated server when fired.** Firing the Meka-Gun plays its laser sound through Mekanism's client-only sound handler on both sides. On a dedicated server that handler does not exist, so the first shot stops the server with an error; in singleplayer the shot is heard twice. The sound now plays on the client only. Nothing else changes. None of Mekanism Weapons' code is copied.

**Idea:** Collections Of Optimizations (mekaweapons.gunClientOnlySound), idea text only

With Collections Of Optimizations: COO's mekaweapons.gunClientOnlySound makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: the sound handler reaches client-only classes (the crash), the original calls it on both sides, ours plays it once on the client and never on the server; switch off = the original.

---

### mekaweapons_gun_laser_server_only

**Since:** 1.0.49 · **Target:** Mekanism Weapons 4.2.1 · **Side:** BOTH (acts on the client) · **Kind:** fix

**Mixin:** [`MekaGunLaserMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mekaweapons_coo49/MekaGunLaserMixin.java)

**Mekanism Weapons: Meka-Gun shots are worked out by the server only.** The client also ran the gun's hit search for every shot and set the target on fire locally, so a mob flickered with fire until the server's state arrived, and the client posted its own attack event. The client now skips that search and uses the value the search returns when nothing is hit (its only use is a server-side beam message). Beams, damage, fire, energy and heat all still come from the server. None of Mekanism Weapons' code is copied.

**Idea:** Collections Of Optimizations (mekaweapons.gunServerOnlyLaser), idea text only

With Collections Of Optimizations: COO's mekaweapons.gunServerOnlyLaser makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: with the switch on the client returns at once and the server runs the original; switch off = the original on both sides.

---

### mekaweapons_bow_offhand_arrow

**Since:** 1.0.49 · **Target:** Mekanism Weapons 3.0 and 4.2.1 · **Side:** BOTH · **Kind:** change

**Mixin:** [`MekaBowOffhandArrowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mekaweapons_coo49/MekaBowOffhandArrowMixin.java)

**Mekanism Weapons: an off-hand Meka-Bow uses its own modules for its arrows.**

**Gameplay fix** (off by default): when the Meka-Bow is drawn in the off hand, its arrows take their gravity, pickup and damage modules from whatever is held in the main hand. With this on, an arrow takes them from the Meka-Bow being drawn. A bow in the main hand works as before. None of Mekanism Weapons' code is copied.

**Idea:** Collections Of Optimizations (mekaweapons.bowOffhandArrowStats), idea text only

With Collections Of Optimizations: COO's mekaweapons.bowOffhandArrowStats makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: the bow being drawn is used only when the item in use is a Meka-Bow; every other case reads the main hand as before; switch off = the original.

**Ships switched off.** Set the key to `true` to use it.

---

### mekaweapons_tana_sweep_full_swing

**Since:** 1.0.49 · **Target:** Mekanism Weapons 4.2.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`MekaTanaSweepMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mekaweapons_tana_coo49/MekaTanaSweepMixin.java)

**Mekanism Weapons: the Meka-Tana sweeps only on a fully charged swing.**

**Gameplay fix** (off by default): with its sweep module the Meka-Tana hits everything around the target at full damage on every click, so spam clicking clears a crowd. With this on the sweep needs a charged swing, as a vanilla sword's sweep does (attack charge above 90 %); a charged swing sweeps as before, and the hit on the target itself is not changed. Mekanism Weapons 3.0 has no Meka-Tana sweep code: with it the switch stands aside quietly (no warning), even when turned on. None of Mekanism Weapons' code is copied.

**Idea:** Collections Of Optimizations (mekaweapons.tanaSweepNeedsFullSwing), idea text only

With Collections Of Optimizations: COO's mekaweapons.tanaSweepNeedsFullSwing makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 32 cases (attack charge 0 to 1, sweep module on and off, switch on and off): switch on sweeps only above a charge of 0.9 with the module on; switch off = the module test alone, as before.

**Ships switched off.** Set the key to `true` to use it.
