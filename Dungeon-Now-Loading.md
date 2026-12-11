# Dungeon Now Loading

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Dungeon Now Loading 2.2** (mod id `dungeonnowloading`): a structure search (`/locate`, an explorer map, a cartographer) no longer assembles every room of Dungeon Now Loading's labyrinth for each candidate chunk it only asks about. The answer is the same, the rooms are assembled by Dungeon Now Loading's own code if something asks for them, and generating the structure in the world is unchanged. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`dungeonnowloading_search_lazy_pieces`](#dungeonnowloading_search_lazy_pieces) | Dungeon Now Loading 2.2 | BOTH | 1.1.1 | opt |

---

### dungeonnowloading_search_lazy_pieces

**Since:** 1.1.1 · **Target:** Dungeon Now Loading 2.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`StructureCheckSearchScopeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonnowloading_search/StructureCheckSearchScopeMixin.java), [`GenericJigsawLazyPiecesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonnowloading_search/GenericJigsawLazyPiecesMixin.java)

**Dungeon Now Loading: a structure search no longer builds the whole labyrinth for every candidate.** A structure search (/locate, an explorer map, a cartographer) only asks, for each candidate chunk, whether the structure could start there. Dungeon Now Loading's structures with an extra surface part (its labyrinth) answer by assembling all their rooms first, also for candidates that then fail the biome test. The explorer map Dungeon Now Loading adds to dungeon chests starts such a search: seconds each time, on the server thread unless another mod moves searches to their own thread. With the switch the assembly is put off inside a search: the answer carries the same position, the search tests the biome there as before, and the rooms are assembled only if something asks for them, by Dungeon Now Loading's own code. Generating the structure in the world is not changed.

**Idea:** ours

**Measured:** three /locate searches for the labyrinth on a dedicated server in this pack (about 520 mods, Tectonic terrain, C2ME) on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): 1.1, 0.3 and 0.8 s with the switch (two runs) and 1.6 to 1.7, 0.8 and 1.5 s without it (three runs). On a client with Async Locator, which gives searches their own thread, during a 114 s flight over new terrain on an otherwise idle Ryzen 9 3900X (12 cores, 32 GB): that thread used 0.02 % of the game's CPU samples instead of 2.5 % and allocated 48 MB instead of 6.6 GB, and the searches its explorer maps started took 0.6 and 3.6 s instead of 6.8 to 16.2 s (one run per setting). Runs that answered every candidate both ways compared 54 candidates and found 0 differences.
