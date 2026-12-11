# Cosmic Horizons

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Cosmic Horizons 0.0.7.3** (mod id `cosmos`): when Cosmic Horizons initialises a dimension it no longer builds its planet data packet while nobody is in that dimension to receive it, and while a server starts, a dimension whose list of planet data files has not changed is not initialised again (in a new world Cosmic Horizons did that for every loaded dimension at each further dimension load). Once the server has started, every reload runs as before. Cosmic Horizons is also one of the MCreator mods that [`mcreator_shared_default_player_variables`](MCreator-mods#mcreator_shared_default_player_variables) covers. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cosmichorizons_reload_unchanged_skip`](#cosmichorizons_reload_unchanged_skip) | Cosmic Horizons 0.0.7.3 | BOTH | 1.0.50 | opt |
| [`cosmichorizons_sync_without_players_skip`](#cosmichorizons_sync_without_players_skip) | Cosmic Horizons 0.0.7.3 | BOTH | 1.0.50 | opt |

---

### cosmichorizons_sync_without_players_skip

**Since:** 1.0.50 · **Target:** Cosmic Horizons 0.0.7.3 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`WorldVariablesSyncMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cosmichorizons_start/WorldVariablesSyncMixin.java)

**Cosmic Horizons: no data packet for a dimension without players.** Whenever Cosmic Horizons initialises a dimension it sends its whole set of planet data to every player in that dimension about ten times, and encodes the full set for each send, also while nobody is there (at every world start, for every dimension). With the switch the packet is not built when the dimension has no player, by the same test the send uses to pick its receivers. Nobody was going to receive it. With a player in the dimension everything is sent as before.

**Idea:** ours

**Measured:** together with cosmichorizons_reload_unchanged_skip (both off in one test), starting a new world on the dedicated server, two runs per setting on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): the server's own start time 16.0 s with both and 29.2 s without. 1,136 data packets with no player to receive them were not built (10,608 with the reload switch off).

---

### cosmichorizons_reload_unchanged_skip

**Since:** 1.0.50 · **Target:** Cosmic Horizons 0.0.7.3 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`DatapackReloadUnchangedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cosmichorizons_start/DatapackReloadUnchangedMixin.java)

**Cosmic Horizons: a dimension with unchanged data is not initialised again during the start.** While a server starts, Cosmic Horizons reloads its data files and rebuilds the planet data of every loaded dimension again and again: in a new world at every dimension load for all dimensions loaded so far, and once more when the server has started. Each rebuild works from the list of data files alone. With the switch a dimension whose list already equals the new one keeps its data during the start: it was built from the same list. The first three such dimensions of every start are rebuilt anyway and their saved data is compared before and after; a difference switches this off for the session with one log line. Once the server has started (a reload command, a data pack sync) every rebuild runs as before.

**Idea:** ours

**Measured:** together with cosmichorizons_sync_without_players_skip, the same test: 16.0 s with both and 29.2 s without. 592 of the 629 dimension rebuilds of a new world's start were left out; the first three were rebuilt and compared (0 differences), and a run that rebuilt and compared all 595 candidates found 0 differences.

**Fixed in 1.1.0.** In single player this control kept the last closed world's server and its levels in memory after the world was left. It now keeps nothing once the server has started.
