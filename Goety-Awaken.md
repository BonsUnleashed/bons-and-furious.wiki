# Goety Awaken

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Goety Awaken 1.3.9.4** (mod id `goetyawaken`), client-side: the four searches its client effects run on every frame, for the Nameless One's fog and fog colour and for the beams of Sorcerer Servants and Bound Sorcerers, skip their walk over the creatures within 64 blocks while the world holds none of those creatures. With one anywhere in the world the searches run in full. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`goetyawaken_scan_presence_gates`](#goetyawaken_scan_presence_gates) | Goety Awaken 1.3.9.4 | CLIENT | 1.0.49 | opt |

---

### goetyawaken_scan_presence_gates

**Since:** 1.0.49 · **Target:** Goety Awaken 1.3.9.4 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`GaFogGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetyawaken_coo49/GaFogGateMixin.java), [`GaBeamGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetyawaken_coo49/GaBeamGateMixin.java)

**Goety Awaken: boss fog and beam effects skip their searches while no such creature exists.** Goety Awaken's client effects search the creatures within 64 blocks of the camera on every frame for its bosses and their summons: the Nameless One for its fog and fog colour, Sorcerer Servants and Bound Sorcerers for their beams (four searches). vanilla_entity_class_count_layer now counts those creatures while Goety Awaken is installed; while the world holds none, each search leaves out its walk over the creatures (see vanilla_entity_walk_skip) and finds nothing, as it would have found nothing. With one anywhere in the world the searches run in full.

**Idea:** Collections Of Optimizations (vanilla.goetyAwakenBossScanOncePerTick), idea text only

With Collections Of Optimizations: COO's vanilla.goetyAwakenBossScanOncePerTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class-count layer and the game's own client level (Ryzen 9 3900X): 160 random worlds with the three creatures (and subclasses of them) absent, far away or near, part entities and pigs: every search the same list (identity and order) and profiler count, the walk left out exactly in the 1,240 searches of a world holding none (11,690 checks, 0 failures); shadow mode 344 comparisons, 0 mismatches; per search with 300 pigs around and none of those creatures 1,681.3 ns and 1,360 B -> 62.1 ns and 136 B (15 rounds, interleaved, median); with a Bound Sorcerer elsewhere in the world (the search runs in full) against the shipped call: 1,447.5 -> 1,446.7 ns beside 300 pigs, 269.0 -> 274.3 ns beside 10 (the shipped call timed again: 1,446.8 and 268.4 ns).
