# Jaden's Nether Expansion

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 205-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Jaden's Nether Expansion 2.3.5** (mod id `netherexp`). One is a fix: an antidote whose stored effect is malformed or no longer exists no longer throws. Since 1.0.36 the Jackhammer Fist, the Pump-Charge Shotgun and the Shotgun Fist reuse one item renderer each on the client. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`netherexp_antidote_effect_guard`](#netherexp_antidote_effect_guard) | Jaden's Nether Expansion 2.3.5 | BOTH | 1.0.30 | fix |
| [`netherexp_item_renderer_reuse`](#netherexp_item_renderer_reuse) | Jaden's Nether Expansion 2.3.5 | CLIENT | 1.0.36 | opt |

---

### netherexp_antidote_effect_guard

**Since:** 1.0.30 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`AntidoteEffectGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_c2/AntidoteEffectGuardMixin.java)

**Nether Expansion: an antidote whose stored effect is malformed or no longer exists no longer throws.** An antidote stores the id of its effect. If that id is malformed, or names an effect that is not registered (for example from a mod that was removed), drawing the item, its tooltip and drinking it all threw an error, the first one every frame. Such an antidote is now treated as having no effect, which is the answer the item already gives for an antidote without one: it is drawn in its custom or default colour, shows no effect line and applies nothing. Every antidote with a valid effect works exactly as before.

**Measured:** offline on Nether Expansion's own class: every registered effect (also as "Awkward" and with a custom colour) gave the same effect, colour and item data; 8,026 malformed, unknown and random ids made the original throw and the fixed method answer "no effect".

---

### netherexp_item_renderer_reuse

**Since:** 1.0.36 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`NetherExpRendererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/NetherExpRendererMixin.java)

**Nether Expansion item renderer reuse.** The Jackhammer Fist, Pump-Charge Shotgun and Shotgun Fist build a new item renderer (with seven dummy block entities) every time they are drawn. The renderer keeps nothing between draws, so one per item is now kept and reused on the render thread and dropped at every resource reload. Same draw calls and pixels.

**Idea:** Collections Of Optimizations (cataclysm.shareItemRenderer), idea text only, widened to other mods

**Measured:** same per-draw construction as the other sites (about 250-400 ns and 1.4 KB before capability listeners); proven from its code (it cannot be built outside the game); the in-game shadow check confirms it.
