# Amendments

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Amendments 2.2.3** (mod id `amendments`), server-side: for an entity standing in a wall lantern's block space, the server sends the lantern's sway message to the players who can see that entity only on ticks where the entity moved, not on every tick (20 a second per mob in a pen lit by wall lanterns). It is a trade-off that ships switched off: a lantern can stay still where it would have twitched, when an entity that did not move on the server still seems to move on your screen. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`amendments_idle_sway_packet_skip`](#amendments_idle_sway_packet_skip) | Amendments 2.2.3 | SERVER | 1.0.49 | change |

---

### amendments_idle_sway_packet_skip

**Since:** 1.0.49 · **Target:** Amendments 2.2.3 · **Side:** SERVER · **Kind:** change

**Mixin:** [`WallLanternSwayMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/amendments_sway/WallLanternSwayMixin.java)

**Wall lanterns send no sway message for entities that stand still.** Every tick, every entity standing in a wall lantern's block space makes the server send a "lantern hit" message to every player who can see that entity: 20 a second per entity, for example in a mob pen lit by wall lanterns. With this on the message is sent only on ticks where the entity moved.

**Trade-off** (off by default): a wall lantern can stay still where it would have twitched, when an entity that did not move on the server still seems to move on your screen.

**Idea:** Collections Of Optimizations (amendments.skipIdleSwaySync), idea text only

With Collections Of Optimizations: COO's amendments.skipIdleSwaySync makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the merged WallLanternBlock (Ryzen 9 3900X): 200,000 calls over random positions and previous positions (-0.0, NaN and one-ulp moves included): 200,002 checks, 0 mismatches (shadow run: 200,003); every message left out also saves building and encoding it (21.2 ns and 80 bytes) and one network send per player tracking the entity

**Ships switched off.** Set the key to `true` to use it.
