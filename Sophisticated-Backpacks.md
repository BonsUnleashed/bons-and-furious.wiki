# Sophisticated Backpacks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Sophisticated Backpacks 3.26.17.2231** (mod id `sophisticatedbackpacks`), server-side: its tick check on every living entity reads its flags straight from the mob's data with one key look-up, instead of building and throwing away an empty data compound each time a mob has no backpack data (twice per mob and tick). Mob backpack spawning, the jukebox upgrade, the backpack contents clean-up and the saved data are unchanged. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`sophisticatedbackpacks_living_tick_fast_exit`](#sophisticatedbackpacks_living_tick_fast_exit) | Sophisticated Backpacks 3.26.17.2231 | SERVER | 1.0.49 | opt |

---

### sophisticatedbackpacks_living_tick_fast_exit

**Since:** 1.0.49 · **Target:** Sophisticated Backpacks 3.26.17.2231 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`SbLivingTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sophisticatedbackpacks_coo49/SbLivingTickMixin.java)

**Sophisticated Backpacks: mobs without backpack data skip its per-tick data reads.** Sophisticated Backpacks looks at every living entity on the server on every tick: it pulls its own data compound out of the mob's persistent data twice (to see whether a backpack should still be added and whether one plays a jukebox upgrade), and each time the mob has no such compound a fresh empty one is built and thrown away, only to read false. The same happens for every monster that leaves the level. With the switch the mob's persistent data is asked exactly as before and the same flag is read with one look-up of the key: no compound there answers false without building one, and a mob that carries the compound reads its flag straight from it. Mob backpack spawning, the jukebox upgrade and the backpack contents clean-up work as before, and the saved data is the same.

**Idea:** Collections Of Optimizations (sophisticatedbackpacks.skipEntityDataChecks), idea text only

With Collections Of Optimizations: COO's sophisticatedbackpacks.skipEntityDataChecks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Sophisticated Backpacks' own handler (Core Ultra 9 285K): 6,000 pairs of mobs with every data state (none, empty, other mods' keys, the key holding something else, the compound with any of its flags, unusual data classes), ticked and removed: the same persistent data, saved bytes and call counts after every call (64,100 checks, 0 failures). Per mob tick, stock -> switch: a zombie without backpack data 19.9 -> 12.6 ns and 96 -> 0 bytes, a pig 11.4 -> 7.8 ns, a zombie wearing a backpack 43.3 -> 37.1 ns, 2,048 mixed mobs 26.8 -> 17.0 ns and 102 -> 0 bytes; no measured path slower (lowest: persistent data of a CompoundTag subclass, 21.7 -> 22.0 ns, 0.99x).
