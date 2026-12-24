# Quark

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Quark 4.0-460** (mod id `quark`). Quark gives every item stack a map for its attribute tooltips as soon as the stack is made, although only a stack whose tooltip is shown uses it. The map is now made when something first asks for it, so every other stack is 48 bytes smaller. Tooltips are the same. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`quark_item_attribute_map_lazy`](#quark_item_attribute_map_lazy) | Quark 4.0-460 | BOTH | 1.1.3 | opt |

---

### quark_item_attribute_map_lazy

**Since:** 1.1.3 · **Target:** Quark 4.0-460 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ItemStackLazyAttributesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/quark_lazy_attributes/ItemStackLazyAttributesMixin.java)

**Quark: item stacks get their attribute tooltip map only when it is used.** Quark gives every item stack a map for its attribute tooltips and creates it together with the stack, although only a stack whose tooltip is shown ever uses it. With the switch the map is created when something first asks for it. Tooltips are the same; every other stack is 48 bytes smaller.

**Idea:** Collections Of Optimizations (quark.lazyCapturedAttributes), idea text only; the code is ours

**Measured:** one million new item stacks with the real Quark classes: 120 -> 72 bytes allocated and 99 -> 51 bytes kept in memory per stack; the time to make a stack does not change.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `quark.lazyCapturedAttributes` is on, with one log line, because both make the same change. The rule comes from its patch list and option texts; the two mods were not run together.
