# Lethality

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Lethality 0.4.1** (mod id `lethality`): the Backup SOS and Ultra Backup SOS charms no longer crash a dedicated server whenever it builds their name (an anvil rename, `/give` feedback, a chat or death message naming the item); on a client nothing changes. The second is a trade-off that ships switched off: the Blade Mode and HF Meowrasama handlers run only at the end of each player tick instead of at its start and end, so in Blade Mode nearby mobs are given Slowness III once a tick instead of twice, but they can lose their slowness one tick earlier and the speed boost can start or stop one tick later. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`lethality_blade_mode_end_phase_only`](#lethality_blade_mode_end_phase_only) | Lethality 0.4.1 | SERVER | 1.0.49 | change |
| [`lethality_sos_name_server_fallback`](#lethality_sos_name_server_fallback) | Lethality 0.4.1 | BOTH | 1.0.49 | fix |

---

### lethality_sos_name_server_fallback

**Since:** 1.0.49 · **Target:** Lethality 0.4.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`LethalitySosNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lethality_coo49/LethalitySosNameMixin.java)

**Lethality: the Backup SOS charms' names no longer crash a dedicated server.** The Backup SOS and Ultra Backup SOS charms colour their name and tooltip with a copy of Lethality's gradient helper that reads the animation tick from the client. On a dedicated server that read answers nothing and the server throws a NullPointerException whenever it builds the charm's name (an anvil rename, /give feedback, a chat or death message naming the item). Fix: the server then uses the tick Lethality's own helper falls back to (the clock in 50 ms steps), so the name is built; on a client the read always answers and nothing changes.

**Idea:** Collections Of Optimizations (lethality.fixServerSideSosName), idea text only

With Collections Of Optimizations: COO's lethality.fixServerSideSosName makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Lethality's own classes: on a dedicated server 2,406 of 3,000 name and tooltip builds threw NullPointerException without the switch and all 2,406 built the same text as Lethality's own helper with it; 3,000 client builds identical with and without the switch (Ryzen 9 3900X).

---

### lethality_blade_mode_end_phase_only

**Since:** 1.0.49 · **Target:** Lethality 0.4.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`LethalityBladeModePhaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/lethality_coo49/LethalityBladeModePhaseMixin.java)

**Lethality: Blade Mode's area slowness and speed boost run once per player tick.** Lethality's Blade Mode and HF Meowrasama handlers run at the start and again at the end of every player tick. In Blade Mode the first searches every living entity within 5 blocks and gives each mob Slowness III again, twice a tick; otherwise it removes its two speed modifiers twice a tick. With the switch both handlers run at the end of the tick only.

**Trade-off** (off by default): on the tick Blade Mode ends nearby mobs lose their slowness one tick earlier, the speed boost starts or stops one tick later when Blade Mode is gained or lost between ticks, and other mods see one effect event pair less per mob per tick. Nothing is saved differently.

**Idea:** Collections Of Optimizations (lethality.skipDuplicateTickPhases), idea text only

With Collections Of Optimizations: COO's lethality.skipDuplicateTickPhases makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Lethality's own handlers: one player tick in Blade Mode among 12 mobs 1,947.6 ns and 1,072 bytes -> 1,012.1 ns and 536 bytes, without Blade Mode 55.7 -> 35.4 ns; in 300 twin worlds (901 player ticks) the mobs' slowness and every speed modifier after each tick as without the switch (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
