# ForgeEndertech

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **ForgeEndertech 11.1.6.0** (mod id `forgeendertech`), the library of AdLods and the other EnderTech mods: while a server starts, each of its config files is read from disk once, and ForgeEndertech's own parser gets the same bytes at every later load of that file during the start. ForgeEndertech rebuilds its table of biome winds every time a dimension loads, from every file of `config/forgeendertech/Biomes`, and loads each file twice. A file it saves, or one that failed to load, is read from disk again, and nothing is kept once the server has started. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`forgeendertech_start_config_reads_once`](#forgeendertech_start_config_reads_once) | ForgeEndertech 11.1.6.0 | BOTH | 1.0.50 | opt |

---

### forgeendertech_start_config_reads_once

**Since:** 1.0.50 · **Target:** ForgeEndertech 11.1.6.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ConfigurationStartReadsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/endertech_start_reads/ConfigurationStartReadsMixin.java)

**ForgeEndertech: each config file is read from disk once per server start.** ForgeEndertech (the library of AdLods and the other EnderTech mods) rebuilds its table of biome winds every time a dimension loads: it loads every file of config/forgeendertech/Biomes, each file twice, and every load creates the folders, asks whether the file exists and can be read, opens it and parses it. A pack with 442 biomes and 34 dimensions does that 30,056 times at every world start, for 34 equal tables. While the server is starting, the switch reads each file from disk once and hands the same bytes to ForgeEndertech's own parser at every later load, so every config object, every value and every random draw of the mod is as before. A file ForgeEndertech saves, or one that failed to load, is read from disk again, and nothing is kept once the server has started. Exact variant: a config file that something other than ForgeEndertech changes or removes while the server is starting is read again at the first level load after the start, not at the next dimension's load.

**Idea:** ours

**Measured:** starting a new world on the dedicated server, two runs per setting on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): the server's own start time 16.0 s with the switch and 31.2 s without, launch to ready 103.0 s instead of 117.9 s. 35,206 config loads came from memory and 494 from disk; a run that read every load from disk and compared found 0 differences in 140,824 answers and files.

**Fixed in 1.1.0.** In single player this control kept its start-time copies of the config files, and with them the server, after the server had started. It now keeps nothing.
