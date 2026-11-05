# Jaden's Nether Expansion

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Jaden's Nether Expansion 2.3.5** (mod id `netherexp`). Two are fixes: an antidote whose stored effect is malformed or no longer exists no longer throws, and since 1.0.49 hovering a sanctum compass no longer adds an empty data tag to it. Since 1.0.36 the Jackhammer Fist, the Pump-Charge Shotgun and the Shotgun Fist reuse one item renderer each on the client. Since 1.0.49 a lit treacherous candle takes its players from the world's player list instead of searching every entity around it on every tick; it stands down while Valkyrien Skies is installed. A trade-off that ships switched off refreshes the candle's Betrayed effect about every 5 seconds instead of on every tick, so its timer counts down from 10 to 5 seconds and jumps back. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`netherexp_antidote_effect_guard`](#netherexp_antidote_effect_guard) | Jaden's Nether Expansion 2.3.5 | BOTH | 1.0.30 | fix |
| [`netherexp_candle_effect_refresh_half`](#netherexp_candle_effect_refresh_half) | Jaden's Nether Expansion 2.3.5 | SERVER | 1.0.49 | change |
| [`netherexp_candle_player_scan_lean`](#netherexp_candle_player_scan_lean) | Jaden's Nether Expansion 2.3.5 | SERVER | 1.0.49 | opt |
| [`netherexp_compass_tooltip_no_tag_write`](#netherexp_compass_tooltip_no_tag_write) | Jaden's Nether Expansion 2.3.5 | BOTH | 1.0.49 | fix |
| [`netherexp_item_renderer_reuse`](#netherexp_item_renderer_reuse) | Jaden's Nether Expansion 2.3.5 | CLIENT | 1.0.36 | opt |

---

### netherexp_antidote_effect_guard

**Since:** 1.0.30 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`AntidoteEffectGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_c2/AntidoteEffectGuardMixin.java), [`AntidoteLookupMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_c2/AntidoteLookupMemoMixin.java), [`AntidoteTagReadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_c2/AntidoteTagReadMixin.java)

**Nether Expansion: an antidote whose stored effect is malformed or no longer exists no longer throws.** An antidote stores the id of its effect. If that id is malformed, or names an effect that is not registered (for example from a mod that was removed), drawing the item, its tooltip and drinking it all threw an error, the first one every frame. Such an antidote is now treated as having no effect, which is the answer the item already gives for an antidote without one: it is drawn in its custom or default colour, shows no effect line and applies nothing. Every antidote with a valid effect works exactly as before.

**Measured:** offline on Nether Expansion's own class: every registered effect (also as "Awkward" and with a custom colour) gave the same effect, colour and item data; 8,026 malformed, unknown and random ids made the original throw and the fixed method answer "no effect".

---

### netherexp_item_renderer_reuse

**Since:** 1.0.36 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`NetherExpRendererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/NetherExpRendererMixin.java)

**Nether Expansion item renderer reuse.** The Jackhammer Fist, Pump-Charge Shotgun and Shotgun Fist build a new item renderer (with seven dummy block entities) every time they are drawn. The renderer keeps nothing between draws, so one per item is now kept and reused on the render thread and dropped at every resource reload. Same draw calls and pixels.

**Idea:** Collections Of Optimizations (cataclysm.shareItemRenderer), idea text only, widened to other mods

**Measured:** same per-draw construction as the other sites (about 250-400 ns and 1.4 KB before capability listeners); proven from its code (it cannot be built outside the game); the in-game shadow check confirms it.

---

### netherexp_compass_tooltip_no_tag_write

**Since:** 1.0.49 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** BOTH (the tooltip is shown on the client) · **Kind:** fix

**Mixin:** [`SanctumCompassTooltipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_coo49/SanctumCompassTooltipMixin.java)

**Nether Expansion: hovering a sanctum compass no longer changes it.** The sanctum compass's tooltip read its two flags through a call that adds an empty data tag to a compass that has none. Hovering such a compass (in a chest, in the creative tab) changed the client's copy only, so the next click in that container made the server resend the slot, and the creative inventory sent the changed copy back to the server. The tooltip now reads the existing tag, or an empty one that is never attached: the same lines, and the compass stays as it was. Nothing else changes. None of Nether Expansion's code is copied.

**Idea:** Collections Of Optimizations (netherexp.leanSanctumCompassTooltip), idea text only

With Collections Of Optimizations: COO's netherexp.leanSanctumCompassTooltip makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: with the switch off hovering an untagged compass attached a tag (the bug), with it on the compass keeps no tag; all 16 combinations of its flags give the same tooltip lines and the same tag.

---

### netherexp_candle_effect_refresh_half

**Since:** 1.0.49 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** SERVER · **Kind:** change

**Mixin:** [`TreacherousCandleRefreshMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_coo49/TreacherousCandleRefreshMixin.java)

**Nether Expansion: treacherous candles refresh Betrayed every 5 seconds.** A lit treacherous candle gives every player within 16 blocks the Betrayed effect (10 seconds) again on every tick. Each re-give updates the effect and sends an effect packet to that player: 20 per second per player for the whole candle fight. With the switch on, the re-give is skipped while the player's Betrayed (level I) still has 5 seconds or more left, so it is refreshed about every 5 seconds.

**Trade-off** (off by default): the effect's timer in the inventory counts down from 10 to 5 seconds and jumps back, instead of always showing 10 seconds; the effect never runs out while the player stays in range, and stepping out of range still removes it at once.

**Idea:** Collections Of Optimizations (netherexp.throttleCandleEffectRefresh), idea text only

With Collections Of Optimizations: COO's netherexp.throttleCandleEffectRefresh makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: switch off = the original call on every tick in all 9 cases; on = skipped exactly for level I, not ambient, 100 or more ticks left. Effect updates per player near a lit candle: 20 per second -> about 1 per 5 seconds (by construction).

**Ships switched off.** Set the key to `true` to use it.

---

### netherexp_candle_player_scan_lean

**Since:** 1.0.49 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`TreacherousCandlePlayerScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_coo49/TreacherousCandlePlayerScanMixin.java)

**Nether Expansion: treacherous candles find their players in the player list.** A lit treacherous candle searches every entity around it for players on every tick, to give them its effect and boss bar. The switch takes the same players from the world's player list instead (not spectating, inside the same box, in the same area the search covers): the same players, so the same effects and boss bars; only their order differs, which nothing in the candle looks at. With Valkyrien Skies installed (as in this pack) the switch stands down, because Valkyrien Skies changes these searches near its ships. None of Nether Expansion's code is copied.

**Idea:** Collections Of Optimizations (netherexp.leanCandlePlayerScan), idea text only

With Collections Of Optimizations: COO's netherexp.leanCandlePlayerScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes with vanilla's entity search: 4,000 random candles (5,895 players found, spectators and very large players among them) give the same players; one candle tick's search 668 ns and 848 bytes -> 54 ns and 120 bytes (Ryzen 9 3900X, interleaved medians).
