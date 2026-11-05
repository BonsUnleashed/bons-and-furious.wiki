# Torchmaster

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Torchmaster 20.1.9** (mod id `torchmaster`), both server-side: the spawn check takes Torchmaster's light registry from a handle kept per level instead of walking every capability provider of the level, and mega torches test the distance before their entity block list. Both are trade-offs that ship switched off, although neither changes which spawns are blocked: the first measured from 9 percent slower to 17 percent faster with few capability providers on a level, and the second costs about 4 ns more when a torch in range is asked about a mob that is not on its list. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`torchmaster_level_registry_handle`](#torchmaster_level_registry_handle) | Torchmaster 20.1.9 | SERVER | 1.0.49 | change |
| [`torchmaster_megatorch_range_first`](#torchmaster_megatorch_range_first) | Torchmaster 20.1.9 | SERVER | 1.0.49 | change |

---

### torchmaster_level_registry_handle

**Since:** 1.0.49 · **Target:** Torchmaster 20.1.9 · **Side:** SERVER · **Kind:** change

**Mixin:** [`TorchmasterRegistryHandleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/torchmaster_coo49/TorchmasterRegistryHandleMixin.java)

**Torchmaster: the spawn check reuses the level's light registry handle.** Every mob the game is about to place (natural spawning, spawners, structures) goes through Torchmaster's spawn check, which first asks the level for Torchmaster's light registry: a walk over every capability provider any mod attached to that level, then a small wrapper chain that allocates before the registry looks at a single torch. With the switch the registry is taken from the capability handle Bons and Furious keeps per level (used again only while it is still the answer the level would give) and asked directly. Every spawn is blocked or allowed exactly as before.

**Trade-off** (off by default): nothing in the game changes, but the measured speed depends on the pack and the run: with few capability providers on the level the check measured anywhere from 9 percent slower to 17 percent faster, so it is left for packs with many mods attaching data to levels.

**Idea:** Collections Of Optimizations (torchmaster.cacheLevelLightRegistry), idea text only

With Collections Of Optimizations: COO's torchmaster.cacheLevelLightRegistry makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Torchmaster's own handler and registry (Ryzen 9 3900X): 3,000 random levels with 113,477 checks between 36,523 changes (capabilities invalidated and revived, providers replaced or removed, another mod's registry answering first, a broken provider, torches placed and removed): the same answers, torch calls and errors (133,483 checks with the other Torchmaster switch, 0 failures; the handle check of the shadow mode 21,747 times, 0 mismatches). Per check with 8 providers, fresh JVMs: no torch 7.7 -> 7.3 ns; 1, 3, 9 and 20 torches 0.91x to 1.18x the original.

**Ships switched off.** Set the key to `true` to use it.

---

### torchmaster_megatorch_range_first

**Since:** 1.0.49 · **Target:** Torchmaster 20.1.9 · **Side:** SERVER · **Kind:** change

**Mixin:** [`TorchmasterMegatorchRangeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/torchmaster_coo49/TorchmasterMegatorchRangeMixin.java)

**Torchmaster: mega torches test the distance before their entity block list.** For every spawn attempt Torchmaster asks every mega torch in the dimension whether it blocks that mob, and each torch first looks the mob's type up in its block list (a reverse registry look-up and a set probe) before the distance test that rules out almost every torch. With the switch the distance test runs first and the block list is asked only for torches in range, each test at most once. A spawn is blocked in exactly the same cases as before.

**Trade-off** (off by default): nothing in the game changes, but a torch near the spawn asked about a mob that is not on its block list (a passive mob next to your base) now runs the distance test it used to skip: about 4 ns more per such check, while every torch out of range is answered several times faster.

**Idea:** Collections Of Optimizations (torchmaster.megaTorchRangeCheckFirst), idea text only

With Collections Of Optimizations: COO's torchmaster.megaTorchRangeCheckFirst makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Torchmaster's own mega torch (Ryzen 9 3900X): 20,000 random spawns (torch and spawn positions, radii 0 to 130, listed and unlisted types): the same answer every time. Ten far torches: a zombie 288 -> 51 ns, a pig 189 -> 55 ns per spawn and 320 -> 0 bytes; one torch in range: a zombie 19.7 -> 19.4 ns, a pig 13.3 -> 17.5 ns (fresh JVMs).

**Ships switched off.** Set the key to `true` to use it.
