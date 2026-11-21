# Moonlight Library

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Moonlight Library 1.20-2.16.19** (mod id `moonlight`): while a player holds an unlocked map, the game checks the map's banners for every block column it samples, thousands of times per tick, and Moonlight adds a refresh of its own block markers to each of those checks. That refresh is now skipped on maps that hold no Moonlight block marker, where it would find and change nothing; a map with any block marker refreshes exactly as before. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`moonlight_empty_marker_refresh_skip`](#moonlight_empty_marker_refresh_skip) | Moonlight Lib 1.20-2.16.19 (2.16.37 identical) | BOTH | 1.0.49 | opt |

---

### moonlight_empty_marker_refresh_skip

**Since:** 1.0.49 · **Target:** Moonlight Lib 1.20-2.16.19 (2.16.37 identical) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MoonlightEmptyMarkerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/moonlight_c49/MoonlightEmptyMarkerMixin.java)

**Moonlight: no map marker refresh while a map holds no block markers.** While a player holds an unlocked map, the game checks the map's banners once for every block column it samples (thousands of calls per tick), and Moonlight adds a refresh of its own block markers to each of those checks: two new lists, a walk over the map's block markers and two list callbacks, also on maps that hold no such marker. The switch skips that refresh while the map holds no Moonlight block marker, where the walk finds nothing and changes nothing. A map with any block marker refreshes exactly as before.

**Idea:** Collections Of Optimizations (moonlight.skipEmptyMapMarkerScan), idea text only

With Collections Of Optimizations: COO's moonlight.skipEmptyMapMarkerScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 55,203 banner checks on maps with and without markers, markers added and removed in between: the same markers and decorations (110,407 checks, 0 failures); one banner check 7.39 -> 5.82 ns on a map without markers, 18.13 -> 15.67 ns with one marker elsewhere, no memory either way (7 child-JVM rounds each, alternating, median).
