# Konkrete

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Konkrete 1.8.0** (mod id `konkrete`), client-side: Konkrete's volume thread, which wakes every 100 ms for the whole session to follow the master volume for sounds registered through Konkrete, is started when the first such sound is registered instead of at client setup. FancyMenu requires Konkrete but registers no sound, so in a pack where no mod registers one the thread never runs; a registered sound gets its volume as before. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`konkrete_volume_thread_lazy_start`](#konkrete_volume_thread_lazy_start) | Konkrete 1.8.0 | CLIENT | 1.0.49 | opt |

---

### konkrete_volume_thread_lazy_start

**Since:** 1.0.49 · **Target:** Konkrete 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SoundHandlerLazyStartMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/konkrete_c49/SoundHandlerLazyStartMixin.java)

**Konkrete's volume thread starts with its first sound.** At client setup Konkrete starts a thread that wakes every 100 ms for the whole session to follow the master volume for the sounds mods register through Konkrete. FancyMenu requires Konkrete but registers no sound, so in most packs that thread only ever looks at an empty list. The thread is now still created at the same moment with the same name and settings, but started when the first sound is registered through Konkrete. Exact variant: until a mod registers its first sound through Konkrete there is no volume thread; that sound's volume is set by Konkrete's registration itself, as before, and the thread's first pass then sets it once more to the same value.

**Idea:** Collections Of Optimizations (konkrete.deferSoundVolumeThread), idea text only

With Collections Of Optimizations: COO's konkrete.deferSoundVolumeThread makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** with no sound registered, no volume thread instead of one waking 9.3 times a second; registering a sound 509.8 -> 509.6 us (a known one 10.9 -> 10.8 ns); Konkrete's start 1.69 -> 2.18 ms once per session.
