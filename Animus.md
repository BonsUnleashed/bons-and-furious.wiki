# Animus

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Animus 3.0.35** (mod id `animus`), client-side: while the Sigil of Equivalency is held and aimed at a block, its preview looks again at the blocks its last search looked at, in the same order, and hands back the same outline while none of them changed, instead of rebuilding its search (up to 65 by 65 blocks at the largest radius) on every frame. At the first changed block the search carries on from there, so the same blocks are read and the same outline is drawn. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`animus_equivalency_preview_memo`](#animus_equivalency_preview_memo) | Animus 3.0.35 | CLIENT | 1.0.49 | opt |

---

### animus_equivalency_preview_memo

**Since:** 1.0.49 · **Target:** Animus 3.0.35 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EquivalencyPreviewMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/animus_coo49/EquivalencyPreviewMemoMixin.java)

**Animus: the Sigil of Equivalency preview re-reads its last search.** While the Sigil of Equivalency is held and aimed at a block, Animus rebuilds its preview on every frame: a search over the aimed face's plane (up to 65 by 65 blocks at the largest radius) with a new set, queue and position object for every neighbour. The switch keeps the positions the last search looked at, in order, and on the next frame looks at them again in the same order: while every block is unchanged it hands back the same outline without rebuilding the search, and at the first changed block it carries on from there. The same blocks are read in the same order and the same outline is drawn.

**Idea:** Collections Of Optimizations (animus.cacheEquivalencyPreview), idea text only

With Collections Of Optimizations: COO's animus.cacheEquivalencyPreview makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Animus 3.0.35 (Ryzen 9 3900X): 1,665 frames in 300 random scenes (all faces, radii 0 to 32, block edits, aim, radius, face and block changes): the same outline and the same block reads in the same order in every frame. A frame with nothing changed: radius 1 (the default) 933 -> 252 ns and 1,976 -> 336 bytes; radius 8 36.0 -> 8.4 microseconds; radius 32 700 -> 162 microseconds and 885 -> 118 KB.
