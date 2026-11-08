# Biomancy

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Biomancy 2.9.8.1-alpha.0 (and 2.8.19.0)** (mod id `biomancy`), server-side: queries to the spatial database that holds the shapes of its cradles, membranes and flesh veins, made on spawn checks and block ticks, reuse each dimension's name instead of building it as new text every time. On 2.8.19.0 they also reuse the database the server keeps instead of looking it up again on every query; every query sees the same results. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`biomancy_spatial_query_memo`](#biomancy_spatial_query_memo) | Biomancy 2.9.8.1-alpha.0 (and 2.8.19.0) | SERVER | 1.0.49 | opt |

---

### biomancy_spatial_query_memo

**Since:** 1.0.49 · **Target:** Biomancy 2.9.8.1-alpha.0 (and 2.8.19.0) · **Side:** SERVER · **Kind:** opt

**Mixins:** [`SdbiLevelKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomancy_coo49/SdbiLevelKeyMixin.java), [`SpatialManagerLevelKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomancy_coo49/SpatialManagerLevelKeyMixin.java), [`SpatialStorageMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomancy_coo49/SpatialStorageMemoMixin.java)

**Biomancy: spatial queries reuse the dimension key and the database handle.** Biomancy keeps the shapes of its cradles, membranes and flesh veins in a spatial database and asks it on spawn checks and block ticks. Every query first builds the dimension's name as a new piece of text, used only to look things up. In 2.8.19.0 every query also looks the database up again: the world folder path resolved and turned into text, two new small objects and the saved-data lookup, for the one database the server keeps all along (2.9.8.1 keeps its databases itself). The switch keeps each dimension's name (the same characters) and, in 2.8.19.0, the database the lookup returned for that server, dropped when Biomancy closes it: every query sees the same results. None of Biomancy's code is copied.

**Idea:** Collections Of Optimizations (biomancy.cacheSpatialLevelKey, biomancy.cacheSpatialStorage), idea text only

With Collections Of Optimizations: COO's biomancy.cacheSpatialLevelKey, biomancy.cacheSpatialStorage makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes of both builds: the same key for 7 dimensions and the identical database for 3 dimensions on 2 servers, before and after close(); a dimension key 11.96 ns and 88 bytes -> 1.78 ns and 0 bytes (2.9.8.1; 2.8.19.0: 9.98 -> 1.76 ns), a 2.8.19.0 database lookup 187.5 ns and 392 bytes -> 1.3 ns and 0 bytes (Core Ultra 9 285K, interleaved medians).
