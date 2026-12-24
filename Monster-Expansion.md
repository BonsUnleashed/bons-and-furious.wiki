# Monster Expansion

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Monster Expansion 0.7.6** (mod id `monsterexpansion`). For the path finder of one boss the mod copies every chunk that loads on the server, block by block. The copy now leaves out the sky and asks each kind of block once. The map the path finder reads is the same bit for bit. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`monsterexpansion_path_chunk_copy`](#monsterexpansion_path_chunk_copy) | Monster Expansion 0.7.6 | BOTH | 1.1.4 | opt |

---

### monsterexpansion_path_chunk_copy

**Since:** 1.1.4 · **Target:** Monster Expansion 0.7.6 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`PathChunkCopyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/monsterexpansion_path/PathChunkCopyMixin.java)

**Monster Expansion: the boss's path map skips the sky and asks each block state once.** For the path finder of one boss, Monster Expansion copies every chunk that loads on the server into a small map of passable, solid, fluid and dangerous blocks. It asks for every single block of the whole world height, although most of that is sky, and the path finder never reads the map from y 320 up. With the switch, sections that hold only air and sections nobody can read are left out, and each kind of block state is asked once per chunk instead of once per block. Blocks whose shape depends on their place are still asked one by one. The map the path finder reads is the same bit for bit.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X, real chunk classes, world height -64 to 832: 1.15 ms before and 0.32 ms after per land chunk, 1.13 and 0.28 ms per ocean chunk, 2.05 and 0.75 ms per high mountain chunk. Recorded with JFR while a dedicated server pregenerated 2 x 1,024 new chunks in this pack (about 520 mods, Tectonic terrain, C2ME), two runs per setting on a Core Ultra 9 285K (24 cores, 64 GB) that had other work to do as well: the copy fell from 1.4 % to 0.4 % of the server's CPU samples. Runs that made both copies compared 115,632 sections and found 0 differences.
