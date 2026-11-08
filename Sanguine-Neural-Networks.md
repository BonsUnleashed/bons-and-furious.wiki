# Sanguine Neural Networks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Eight controls for **Sanguine Neural Networks 2.0.1 (1.2.1 for four controls)** (mod id `sanguine_networks`), four for 2.0.1 and the same four for the mod's 1.x line: a running Virtual Sacrificer works out its data model's figures once per tick instead of for every question (twice per tick in 2.0.1, up to five times in 1.x), and on the client its slot changes no longer rebuild the look of the blocks around it. Two of each are trade-offs that ship switched off: the sacrificer sends its block data only when it differs from what it last sent (an idle one sends nothing, but each packet that still goes out costs about 4 % more to build), or a running one updates nearby players when a cycle starts or ends instead of every tick (anything else that reads the client's copy, such as a tooltip mod, shows the energy and progress of the last packet). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`sanguinenetworks_client_sync_no_remesh`](#sanguinenetworks_client_sync_no_remesh) | Sanguine Neural Networks 2.0.1 | CLIENT | 1.0.49 | opt |
| [`sanguinenetworks_leo_client_sync_no_remesh`](#sanguinenetworks_leo_client_sync_no_remesh) | Sanguine Neural Networks 1.2.1 | CLIENT | 1.0.49 | opt |
| [`sanguinenetworks_leo_sync_dedup`](#sanguinenetworks_leo_sync_dedup) | Sanguine Neural Networks 1.2.1 | SERVER | 1.0.49 | change |
| [`sanguinenetworks_leo_sync_relevant_only`](#sanguinenetworks_leo_sync_relevant_only) | Sanguine Neural Networks 1.2.1 | SERVER | 1.0.49 | change |
| [`sanguinenetworks_leo_tick_stats_reuse`](#sanguinenetworks_leo_tick_stats_reuse) | Sanguine Neural Networks 1.2.1 | SERVER | 1.0.49 | opt |
| [`sanguinenetworks_sync_dedup`](#sanguinenetworks_sync_dedup) | Sanguine Neural Networks 2.0.1 | SERVER | 1.0.49 | change |
| [`sanguinenetworks_sync_relevant_only`](#sanguinenetworks_sync_relevant_only) | Sanguine Neural Networks 2.0.1 | SERVER | 1.0.49 | change |
| [`sanguinenetworks_tick_stats_reuse`](#sanguinenetworks_tick_stats_reuse) | Sanguine Neural Networks 2.0.1 | SERVER | 1.0.49 | opt |

---

### sanguinenetworks_tick_stats_reuse

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 2.0.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`SacrificerTickStatsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/SacrificerTickStatsMixin.java)

**Sanguine Neural Networks: a Virtual Sacrificer works out its data model's energy cost once for both energy questions.** Every tick a running Virtual Sacrificer asks twice what its data model costs in energy, once to check its energy buffer and once to take the energy out, and each answer works the model out again from the sacrifice recipes, the mob and Hostile Neural Networks' model data. The switch keeps the first answer with the model item it is for and gives it to the second question while the slot holds the same item; nothing the tick does in between touches that item or the data the answer comes from, so the answers are the same. With Extra Hostile Networks loaded the mod's own code runs.

**Idea:** Collections Of Optimizations (sanguinenetworks.cacheTickStats), idea text only

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): 200 random scripts of 400 ticks gave the same state, slots, altar and updates after every tick; against the mod's class as it ships (stock) a running sacrificer's tick 1,842 -> 1,196 ns and 2,872 -> 1,920 bytes; an idle tick (no data model) within the A/A band (two stock copies 1.119 apart; 0.963 and 0.858 against them), no code of the switch runs there.

---

### sanguinenetworks_client_sync_no_remesh

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 2.0.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SacrificerClientSyncMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/SacrificerClientSyncMixin.java)

**Sanguine Neural Networks: a Virtual Sacrificer's slot change on the client no longer rebuilds the blocks around it.** Each time a Virtual Sacrificer's slots change on the client (every slot update while its screen is open), the mod also tells the client's world that the block changed into the same block, and the client then rebuilds the look of the blocks around it although nothing there looks different. The switch leaves that same-block notice out on the client only; the block is still marked changed, and the server sends every update as before. Exact variant: the unchanged chunk sections around the sacrificer are not rebuilt again.

**Idea:** Collections Of Optimizations (sanguinenetworks.skipClientRerender), idea text only

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): of 400 updates (direct and through a slot change, on a server and on a client world) the server still sent all 200 of its block updates and the client's 200 rebuild requests were left out; a server-side update against the mod's class as it ships (stock) 12.4 -> 12.7 ns (per-round median ratio 0.976 and 0.981 against two stock copies, A/A 0.996; 0.983 in an earlier run).

---

### sanguinenetworks_sync_dedup

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 2.0.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`SacrificerSyncDedupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/SacrificerSyncDedupMixin.java)

**Sanguine Neural Networks: a Virtual Sacrificer sends its block data only when it differs from what it last sent.** A Virtual Sacrificer asks for a block update every tick, and every player near it then gets a packet with its whole state (both slots, energy, progress, catalyst, altar), also when nothing changed, as with an idle sacrificer. The switch sends that packet only when the state differs from the last packet the sacrificer sent, or when a player who started watching its chunk got a different state in between; a sacrificer with extra Forge data or capability data on it or its items always sends. After every update each player's client holds the same sacrificer state as before.

**Trade-off** (off by default): what players see stays exactly the same and an idle sacrificer sends nothing, but each packet that still goes out (a running sacrificer sends one every tick) costs the server about 4 % more to build than with the mod's own class.

**Idea:** Collections Of Optimizations (sanguinenetworks.throttleSync, its exact part), idea text only

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): 160 random scripts of 300 updates with 3,953 players starting to watch gave every client the same state as the mod's own packets after every update, with 28,669 packets instead of 48,000; against the mod's class as it ships (stock) an idle sacrificer's update 572 -> 375 ns and no packet, a running one 553 -> 577 ns (per-round median ratio 0.960, and 0.954 against a second stock copy; two stock copies 1.007 apart).

**Ships switched off.** Set the key to `true` to use it.

---

### sanguinenetworks_sync_relevant_only

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 2.0.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`SacrificerSyncRelevantMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/SacrificerSyncRelevantMixin.java)

**Sanguine Neural Networks: a running Virtual Sacrificer updates nearby players when a cycle starts or ends.** As sanguinenetworks_sync_dedup, but the energy and the running progress are left out of the comparison: a working sacrificer sends its packet when a cycle starts or ends, or when its slots, catalyst, blood per cycle or altar change, instead of every tick.

**Trade-off** (off by default): the progress and energy a player's client holds for the sacrificer are refreshed only with those packets; its own screen still shows them live (the screen gets them through its own data), but anything else that reads the client's copy, such as a tooltip mod, shows the values of the last packet.

**Idea:** Collections Of Optimizations (sanguinenetworks.throttleSync), idea text only

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): the same 160 scripts sent 26,367 packets instead of 48,000, every client holding the server's state but the energy and the running progress; a running sacrificer's update with the switch off and on 742 -> 604 ns.

**Ships switched off.** Set the key to `true` to use it.

---

### sanguinenetworks_leo_tick_stats_reuse

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 1.2.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`LeoSacrificerTickStatsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/LeoSacrificerTickStatsMixin.java)

**Sanguine Neural Networks 1.x: a Virtual Sacrificer works out its data model's stats once per tick.** The mod's 1.x line works out what a Virtual Sacrificer's data model is worth up to three times at the start of a tick and twice more for the energy. The switch keeps the tick's first answer with the model item it is for and gives it to the later questions while the slot holds the same item; nothing the tick does in between touches that item or the data the answer comes from, so the answers are the same.

**Idea:** Collections Of Optimizations (sanguinenetworks.cacheTickStats), idea text only

With Collections Of Optimizations: COO's sanguinenetworks.cacheTickStats makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): 200 random scripts of 400 ticks gave the same state, slots, altar and updates after every tick; against the mod's class as it ships (stock) a running sacrificer's tick 5,052 -> 1,248 ns and 10,784 -> 2,720 bytes; an idle tick (empty model slot) within the A/A band (two stock copies 1.062 apart; 0.920 and 0.879 against them, 0.999 and 1.054 in an earlier run), no code of the switch runs there.

---

### sanguinenetworks_leo_client_sync_no_remesh

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 1.2.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LeoSacrificerClientSyncMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/LeoSacrificerClientSyncMixin.java)

**Sanguine Neural Networks 1.x: a Virtual Sacrificer's slot change on the client no longer rebuilds the blocks near it.** The same as sanguinenetworks_client_sync_no_remesh for the mod's 1.x line: on the client a Virtual Sacrificer's slot change no longer tells the world that the block changed into the same block, so the blocks around it are not rebuilt although nothing there looks different; the block is still marked changed, and the server sends every update. Exact variant: the unchanged chunk sections around the sacrificer are not rebuilt again.

**Idea:** Collections Of Optimizations (sanguinenetworks.skipClientRerender), idea text only

With Collections Of Optimizations: COO's sanguinenetworks.skipClientRerender makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): of 400 updates (direct and through a slot change, on a server and on a client world) the server still sent all 200 of its block updates and the client's 200 rebuild requests were left out; a server-side update against the mod's class as it ships (stock) 13.3 -> 13.6 ns (per-round median ratio 0.996 and 0.999 against two stock copies).

---

### sanguinenetworks_leo_sync_dedup

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 1.2.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`LeoSacrificerSyncDedupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/LeoSacrificerSyncDedupMixin.java)

**Sanguine Neural Networks 1.x: a Virtual Sacrificer sends its block data only when it differs from what it last sent.** The same as sanguinenetworks_sync_dedup for the mod's 1.x line: the packet with the sacrificer's whole state that every nearby player gets each tick goes out only when the state differs from the last packet the sacrificer sent, or when a player who started watching its chunk got a different state in between; a sacrificer with extra Forge data or capability data on it or its items always sends. Every client holds the same sacrificer state as before.

**Trade-off** (off by default): what players see stays exactly the same and an idle sacrificer sends nothing, but each packet that still goes out (a running sacrificer sends one every tick) costs the server about 4 % more to build than with the mod's own class.

**Idea:** Collections Of Optimizations (sanguinenetworks.throttleSync, its exact part), idea text only

With Collections Of Optimizations: COO's sanguinenetworks.throttleSync makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): 160 random scripts of 300 updates with 4,039 players starting to watch gave every client the same state as the mod's own packets after every update, with 28,412 packets instead of 48,000; against the mod's class as it ships (stock) an idle sacrificer's update 574 -> 400 ns and no packet, a running one 602 -> 631 ns (per-round median ratio 0.963, and 0.951 against a second stock copy; two stock copies 1.000 apart).

**Ships switched off.** Set the key to `true` to use it.

---

### sanguinenetworks_leo_sync_relevant_only

**Since:** 1.0.49 · **Target:** Sanguine Neural Networks 1.2.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`LeoSacrificerSyncRelevantMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sanguinenetworks_coo49/LeoSacrificerSyncRelevantMixin.java)

**Sanguine Neural Networks 1.x: a running Virtual Sacrificer updates nearby players when a cycle starts or ends.** As sanguinenetworks_leo_sync_dedup, but the energy and the running progress are left out of the comparison: a working sacrificer sends its packet when a cycle starts or ends, or when its slots, catalyst, blood per cycle or altar change, instead of every tick.

**Trade-off** (off by default): the progress and energy a player's client holds for the sacrificer are refreshed only with those packets; its own screen still shows them live (the screen gets them through its own data), but anything else that reads the client's copy, such as a tooltip mod, shows the values of the last packet.

**Idea:** Collections Of Optimizations (sanguinenetworks.throttleSync), idea text only

With Collections Of Optimizations: COO's sanguinenetworks.throttleSync makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the mod's own block entity (Ryzen 9 3900X): the same 160 scripts sent 25,551 packets instead of 48,000, every client holding the server's state but the energy and the running progress; a running sacrificer's update with the switch off and on 696 -> 592 ns.

**Ships switched off.** Set the key to `true` to use it.
