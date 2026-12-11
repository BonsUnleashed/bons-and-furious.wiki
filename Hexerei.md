# Hexerei

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Hexerei 1.20.1-0.4.2.3** (mod id `hexerei`), both client-side: Hexerei carries its own copy of a dynamic light mod, and while its dynamic lights are on, every light query of chunk meshing and every entity drawn looks for the nearest Hexerei light; those lookups now answer at once while nothing is lit. One is a trade-off that ships switched off: it keeps Hexerei's dynamic lights off as Hexerei's own toggle does, so held or dropped torches and Hexerei's glowing entities no longer light up their surroundings through Hexerei and its toggle command cannot turn them back on; other dynamic light mods are not affected. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`hexerei_dynamic_lights_off`](#hexerei_dynamic_lights_off) | Hexerei 1.20.1-0.4.2.3 | CLIENT | 1.0.49 | change |
| [`hexerei_empty_light_scan_fast_path`](#hexerei_empty_light_scan_fast_path) | Hexerei 1.20.1-0.4.2.3 | CLIENT | 1.0.49 | opt |

---

### hexerei_empty_light_scan_fast_path

**Since:** 1.0.49 · **Target:** Hexerei 1.20.1-0.4.2.3 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`HexLightSourceCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hexerei_coo49/HexLightSourceCountMixin.java), [`HexEmptyLightScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hexerei_coo49/HexEmptyLightScanMixin.java)

**Hexerei's dynamic light lookups answer at once while nothing is lit.** Hexerei carries its own copy of a dynamic light mod. While its dynamic lights are on (Hexerei's dynamic_light_toggle), every light query of chunk meshing and every entity drawn in a frame looks for the nearest Hexerei light: it takes the light list's lock and walks the list, and most of the time nothing is lit and the answer is 0. With the switch on, a copy of the list's size, written inside the list's own lock whenever the list changes, lets both lookups answer 0 at once while the list is empty; as soon as anything is lit they run as before.

**Idea:** Collections Of Optimizations (hexerei.skipEmptyLightScan), idea text only

With Collections Of Optimizations: COO's hexerei.skipEmptyLightScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Hexerei's own light code and its light query hook: 400 random histories of 30 light changes gave bit-identical answers from both lookups (300,006 checks, 0 failures); with one thread changing the light list 50,000 times while three threads looked lights up, each of the 415,516 answers was a value the list held during that call; against Hexerei's own class in the same JVM a lookup with nothing lit takes 13.1 -> 4.3 ns and 32 -> 0 bytes, with two lights near 133.0 -> 125.3 ns and with two lights out of reach 119.4 -> 118.7 ns (same-code pair 1.04 and 1.00); per light query of chunk meshing with nothing lit 64.0 -> 56.6 ns, four threads at once about 600 -> 5 to 20 ns per lookup (Ryzen 9 3900X, medians of 11 to 15 interleaved rounds).

---

### hexerei_dynamic_lights_off

**Since:** 1.0.49 · **Target:** Hexerei 1.20.1-0.4.2.3 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`HexDynamicLightsOffMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hexerei_coo49/HexDynamicLightsOffMixin.java)

**Hexerei's bundled dynamic lights off.** Hexerei carries its own copy of a dynamic light mod that no other mod can see. While its dynamic lights are on (Hexerei's dynamic_light_toggle), it adds work to every light query of chunk meshing and to every entity drawn in a frame. With the switch on Hexerei's dynamic lights stay off exactly as with Hexerei's own toggle off: nothing is registered as a light source and both hooks give the game's own light at once. Other dynamic light mods are not affected.

**Trade-off** (off by default): torches and other light items held or dropped, and Hexerei's glowing entities, no longer light up their surroundings through Hexerei, and Hexerei's toggle command cannot turn its lights back on while the switch is on.

**Idea:** Collections Of Optimizations (hexerei.disableDynamicLights), idea text only

With Collections Of Optimizations: COO's hexerei.disableDynamicLights makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Hexerei's own light code and its light query hook: in 200 cases (Hexerei's toggle on and off) no light source was registered; 2,400 light queries with Hexerei's lights on and off gave the game's own light value; per light query with Hexerei's lights on and nothing lit 64.0 -> 39.1 ns (Ryzen 9 3900X, medians of 11 rounds).

**Ships switched off.** Set the key to `true` to use it.
