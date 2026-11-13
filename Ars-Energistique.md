# Ars Énergistique

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Ars Énergistique 1.2.0** (mod id `arseng`). One is a fix: relay splitters no longer add a capability listener to each listed neighbour on every transfer pass (once a second) without ever removing it, so a neighbour that stays no longer collects one more listener every second for as long as both blocks live. The other is a trade-off that ships switched off: block entities whose class never answers capabilities itself no longer get Ars Énergistique's AE2 inventory provider, one less to ask in every capability lookup on them, and one that has AE2's generic inventory only through another mod's capability stops being a source tile. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`arseng_generic_inv_wrapper_gate`](#arseng_generic_inv_wrapper_gate) | Ars Energistique 1.2.0 | BOTH | 1.0.49 | change |
| [`arseng_relay_splitter_listener_leak`](#arseng_relay_splitter_listener_leak) | Ars Energistique 1.2.0 | BOTH | 1.0.49 | fix |

---

### arseng_relay_splitter_listener_leak

**Since:** 1.0.49 · **Target:** Ars Energistique 1.2.0 · **Side:** BOTH (the splitter works on the server) · **Kind:** fix

**Mixin:** [`ArsEngRelayListenerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arseng_coo49/ArsEngRelayListenerMixin.java)

**Ars Energistique: relay splitters stop piling up capability listeners.** Ars Energistique replaces the Ars Nouveau relay splitter's transfer pass (once a second) with its own, which adds a listener to every listed neighbour's source capability on every pass, so that a neighbour removed during the pass is dropped from the splitter's lists. The listeners are never removed: a neighbour that stays collects one more every second for as long as both blocks live, each holding that pass's list, and runs them all when it finally goes. With the switch the pass keeps its listeners to itself: right before it drops the stale neighbours, it runs the listener of every neighbour whose capability went away during the pass, as that capability would have, and then forgets them. A neighbour removed during the pass is still dropped; a listener left behind could only have added to a list nothing reads any more. None of Ars Energistique's code is copied.

**Idea:** Collections Of Optimizations (arseng.skipDeadRelayListeners), idea text only

With Collections Of Optimizations: COO's arseng.skipDeadRelayListeners makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real splitter with Ars Energistique's own change applied: 600 passes over neighbours that stay, one without the capability, a missing block, an unloaded position and four that vanish during a pass: the same lists after every pass in both arms; the original's listener sets grew by one per pass (600 each), the fix's stayed empty (17,488 checks, 0 failures); against the stock class, one splitter tick with six neighbours per list and no stale position, over the first hour of passes: 1,197 ns and 1,003 B -> 371 ns and 400 B (Core Ultra 9 285K; 15 rounds, interleaved, median).

---

### arseng_generic_inv_wrapper_gate

**Since:** 1.0.49 · **Target:** Ars Energistique 1.2.0 · **Side:** BOTH · **Kind:** change

**Mixin:** [`ArsEngInvWrapperGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/arseng_coo49/ArsEngInvWrapperGateMixin.java)

**Ars Energistique: the AE2 inventory source wrapper only where it can work.** Ars Energistique attaches a capability provider to every block entity in the game (signs, beds, banners, skulls, spawners and the rest), which answers its source capability by asking that block entity for AE2's generic internal inventory. A block entity whose class never answers capabilities itself can only have that inventory through another mod's attached capability. With the switch such block entities do not get the provider: one provider less to keep, and to ask in every capability lookup on them.

**Trade-off** (off by default): a block entity that gets AE2's generic inventory only from another mod's attached capability is no longer a source tile for Ars Energistique. None of Ars Energistique's code is copied.

**Idea:** Collections Of Optimizations (arseng.gateGenericInvWrapper), idea text only

With Collections Of Optimizations: COO's arseng.gateGenericInvWrapper makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real attach code: 39 vanilla and Ars Nouveau block entity classes: the provider left out for the 26 that never answer capabilities themselves, kept for the 13 that do, source tiles keep their source provider; every left-out provider answered nothing for item, fluid and energy lookups (476 checks, 0 failures); a capability lookup on such a block entity 3.22 -> 2.64 ns, the attach 592 -> 296 B (Ryzen 9 3900X; 15 rounds, interleaved, median).

**Ships switched off.** Set the key to `true` to use it.
