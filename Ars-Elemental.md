# Ars Elemental

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Ars Elemental 0.6.7.8 and 0.6.8.0** (mod id `ars_elemental`), both gameplay fixes that ship switched off: the 1.5 times heal bonus goes only to a player with an earth focus in a hand or a Curios slot, where as shipped every heal of every creature, mobs, bosses and pets included, gets it while "Enable glyph empowering" is on (its default). The key that opens the curio pouch you wear (J by default) works, because Ars Elemental's own handler for it is hooked up once when the game starts. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`arselemental_curio_pouch_keybind`](#arselemental_curio_pouch_keybind) | Ars Elemental 0.6.7.8 and 0.6.8.0 | CLIENT | 1.0.49 | change |
| [`arselemental_heal_boost_focus_only`](#arselemental_heal_boost_focus_only) | Ars Elemental 0.6.7.8 and 0.6.8.0 | BOTH | 1.0.49 | change |

---

### arselemental_heal_boost_focus_only

**Since:** 1.0.49 · **Target:** Ars Elemental 0.6.7.8 and 0.6.8.0 · **Side:** BOTH (heals happen on the server) · **Kind:** change

**Mixin:** [`HealBoostFocusMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arselemental_coo49/HealBoostFocusMixin.java)

**Ars Elemental: the 1.5x heal bonus goes only to players holding an earth focus.**

**Gameplay fix** (off by default): Ars Elemental means to heal a player holding an earth focus 1.5 times as much while its "Enable glyph empowering" option is on, but it checks the option OR the focus, so with the option on (its default) every heal of every creature in the world is 1.5 times larger: mobs, bosses, pets and players without any focus. With this on the bonus needs both, the option on and a player with an earth focus in a hand or a Curios slot; with the option off nobody gets it. Frozen and Magic Fire act on heals as before. None of Ars Elemental's code is copied.

**Idea:** Collections Of Optimizations (arselemental.fixGlobalHealBoost), idea text only

With Collections Of Optimizations: COO's arselemental.fixGlobalHealBoost makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 32 heals (a zombie and players with an earth focus, a fire focus and none, the option on and off, with and without Frozen and Magic Fire): switch off = Ars Elemental's own amounts; on = the bonus only for the earth focus holder with the option on; Frozen and Magic Fire unchanged.

**Ships switched off.** Set the key to `true` to use it.

---

### arselemental_curio_pouch_keybind

**Since:** 1.0.49 · **Target:** Ars Elemental 0.6.7.8 and 0.6.8.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`CurioPouchKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arselemental_coo49/CurioPouchKeyMixin.java)

**Ars Elemental: the curio pouch key works.**

**Gameplay fix** (off by default): Ars Elemental adds a key that opens the curio pouch you wear (J by default), but the code that should react to it is never hooked up, so the key does nothing. With this on, that code of Ars Elemental's is hooked up once when the game starts, and the key opens the pouch as Ars Elemental wrote it to. None of Ars Elemental's code is copied.

**Idea:** Collections Of Optimizations (arselemental.fixCurioBagKeybind), idea text only

**Measured:** offline on the real class: switch off: no handler is registered, as before; on: one is registered, once, and it is Ars Elemental's own pouch key handler; the key itself registers as before.

**Ships switched off.** Set the key to `true` to use it.
