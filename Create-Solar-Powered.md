# Create: Solar Powered

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Create: Solar Powered 1.2.6** (mod id `createsolar`), client-side: its goggles check looks up Create's goggles class and method once and reuses the answer, instead of looking them up by reflection on every frame. Create 6 has no such method, so every frame ended in an error with a full stack trace that the mod caught and ignored; the screen stays exactly as it was. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`createsolar_goggles_reflection_memo`](#createsolar_goggles_reflection_memo) | Create: Solar Powered 1.2.6 | CLIENT | 1.0.49 | opt |

---

### createsolar_goggles_reflection_memo

**Since:** 1.0.49 · **Target:** Create: Solar Powered 1.2.6 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ClientIntegrationGogglesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/createsolar_c49/ClientIntegrationGogglesMixin.java)

**Create: Solar Powered resolves its goggles check once.** Every frame Create: Solar Powered looks up Create's goggles class and its isWearing method by reflection. Create 6 has no such method, so every frame ends in an error with a full stack trace that the mod catches and ignores, and its overlay never shows. The class and the method lookup are now resolved once and the answer reused: the same class, an equal method (called the same way) or the same miss, so the screen stays exactly as it was; only the per-frame error object is no longer built.

**Idea:** Collections Of Optimizations (createsolar.memoGogglesLookup), idea text only

With Collections Of Optimizations: COO's createsolar.memoGogglesLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the goggles check 1,334 -> 21 ns and 1,616 -> 2 B per frame with Create 6.0.8; Core Ultra 9 285K, median of 7 alternating JVM rounds
