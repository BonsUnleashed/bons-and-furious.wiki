# Jaden's Nether Expansion

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Jaden's Nether Expansion 2.3.5** (mod id `netherexp`), a fix: an antidote whose stored effect is malformed or no longer exists no longer throws. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`netherexp_antidote_effect_guard`](#netherexp_antidote_effect_guard) | Jaden's Nether Expansion 2.3.5 | BOTH | 1.0.30 | fix |

---

### netherexp_antidote_effect_guard

**Since:** 1.0.30 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`AntidoteEffectGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_c2/AntidoteEffectGuardMixin.java)

**Nether Expansion: an antidote whose stored effect is malformed or no longer exists no longer throws.** An antidote stores the id of its effect. If that id is malformed, or names an effect that is not registered (for example from a mod that was removed), drawing the item, its tooltip and drinking it all threw an error, the first one every frame. Such an antidote is now treated as having no effect, which is the answer the item already gives for an antidote without one: it is drawn in its custom or default colour, shows no effect line and applies nothing. Every antidote with a valid effect works exactly as before.

**Measured:** offline on Nether Expansion's own class: every registered effect (also as "Awkward" and with a custom colour) gave the same effect, colour and item data; 8,026 malformed, unknown and random ids made the original throw and the fixed method answer "no effect".
