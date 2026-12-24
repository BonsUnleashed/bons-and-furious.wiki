# Sapience

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Sapience 1.0.0** (mod id `sapience`), a fix. When two threads built the first animals of a new world at the same moment, the world could hang for ever. Two lookup tables of the mod now allow several threads. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`sapience_lookup_cache_concurrent`](#sapience_lookup_cache_concurrent) | Sapience 1.0.0 | BOTH | 1.1.4 | fix |

---

### sapience_lookup_cache_concurrent

**Since:** 1.1.4 · **Target:** Sapience 1.0.0 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`ReflectionHelperMapsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/sapience_lookup_cache/ReflectionHelperMapsMixin.java)

**Sapience: a new world no longer hangs when two threads build its first animals at once.** Sapience remembers how to reach some fields and methods of Minecraft in two plain maps. World generation builds animals on several threads. When two of them fill a map at the same moment, one crashes, its chunk is never finished and the server waits for it for ever. Seen: 2 of 16 starts of a new world in this pack (about 520 mods), without the switch. Fix: both maps become ones that several threads can fill at the same moment. The answers are the same.

**Idea:** ours

**Measured:** test harness, eight threads filling the empty maps at once, 20,000 rounds: without the switch 4,254 and 5,358 failed questions in two runs, with it none in 240,000 rounds, and the same 24 answers. This pack: three new worlds with it, all started without an error. The hang is rare, so that shows that the switch does no harm; that it helps is shown by the harness.
