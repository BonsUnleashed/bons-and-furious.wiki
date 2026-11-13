# FTB XMod Compat

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **FTB XMod Compat 2.1.3** (mod id `ftbxmodcompat`), client-side: with Waystones installed, it adds every waystone the player knows in the current dimension to FTB Chunks' minimap and large map, and the minimap draws each one on its rim on every frame, however far away it is. It is a trade-off that ships switched off: with it on, Waystones markers no longer show on FTB Chunks' maps and the large map's teleport on a marker is gone, while the waystones themselves, teleporting through them and every other map icon stay as they are. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`ftbxmodcompat_waystone_map_icons_off`](#ftbxmodcompat_waystone_map_icons_off) | FTB XMod Compat 2.1.3 | CLIENT | 1.0.49 | change |

---

### ftbxmodcompat_waystone_map_icons_off

**Since:** 1.0.49 · **Target:** FTB XMod Compat 2.1.3 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`WaystoneMapIconsOffMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ftbxmodcompat_c49/WaystoneMapIconsOffMixin.java)

**No Waystones markers on FTB Chunks' maps.** With Waystones installed, FTB XMod Compat adds every waystone the player knows in the current dimension to FTB Chunks' minimap and large map, and the minimap draws every one of them on its rim every frame, however far away it is.

**Trade-off** (off by default): Waystones markers no longer show on FTB Chunks' minimap and large map (and the large map's teleport on a marker is gone); the waystones themselves, teleporting through them and every other map icon are unchanged.

**Idea:** Collections Of Optimizations (ftbchunks.disableWaystoneIcons), idea text only

With Collections Of Optimizations: COO's ftbchunks.disableWaystoneIcons makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** FTB Chunks' minimap icon refresh (every 500 ms) with 10 / 50 / 200 known waystones 218 ns / 2.0 us / 9.9 us -> 2 ns; the per-frame rim drawing of each marker comes on top (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.
