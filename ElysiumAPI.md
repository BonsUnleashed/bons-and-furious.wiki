# ElysiumAPI

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **ElysiumAPI 1.1.3** (mod id `elysium_api`). One is a world-generation control: its biome replacer check runs without new lists, sets and random generators on every biome lookup; that switch carries a modified copy of ElysiumAPI's handler. Since 1.0.49 each block remembers its ElysiumAPI sound transformer until the transformer list or the block's tags change, instead of a fresh search through every transformer each time the block is asked for its sound (each step of every walking mob, every block placed, broken or hit). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`elysium_lean_replacer`](#elysium_lean_replacer) | ElysiumAPI 1.1.3 | BOTH | 1.0.36 | opt |
| [`elysium_sound_transformer_memo`](#elysium_sound_transformer_memo) | ElysiumAPI 1.1.3 | BOTH | 1.0.49 | opt |

---

### elysium_lean_replacer

**Since:** 1.0.36 · **Target:** ElysiumAPI 1.1.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ElysiumLeanHandlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/elysium_replacer/ElysiumLeanHandlerMixin.java), [`MultiNoiseParametersInvoker`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/elysium_replacer/MultiNoiseParametersInvoker.java)

**ElysiumAPI: the biome replacer check runs without throwaway objects.** ElysiumAPI checks every biome lookup of a world generator for biome replacements. Each lookup asked the mod loader whether TerraBlender is installed, copied the data-driven replacer list into a new list, and created a HashSet and a new random generator (whose constructor touches one counter shared by every thread). Biome filling and Distant Horizons' world generation make thousands of lookups per chunk. The check now asks about TerraBlender once, reads the replacer list once per loaded world, and computes each seeded random number directly with java.util.Random's own formula; the replacers, their order, the seeds and the chosen biomes are unchanged, and the biome is still computed twice as before. ElysiumAPI is GPL-2.0 / LGPL-2.1; this is a modified version of its handler.

**Idea:** ours

**Measured** (Core Ultra 9 285K, 15 interleaved rounds): 860 -> 300 bytes per biome lookup with replacers (848 -> 352 without), time -2% (-8% where the climate sample is cheap); 120,000 lookups and 2,000,000 random numbers identical.

**Since 1.0.38.** Collections Of Optimizations 4.6 removes the ElysiumAPI mixin this switch works inside. The switch now steps aside when another mod does that, with one log line that names it. With 1.0.36 that combination stopped the game at start; set `elysium_lean_replacer=false` there.

---

### elysium_sound_transformer_memo

**Since:** 1.0.49 · **Target:** ElysiumAPI 1.1.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ElysiumSoundMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/elysium_sound_memo/ElysiumSoundMemoMixin.java), [`HolderReferenceTagsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/elysium_sound_memo/HolderReferenceTagsAccessor.java)

**Blocks remember their ElysiumAPI sound transformer.** Every time a block is asked for its sound (each step of every walking mob, every block placed, broken, hit or landed on, and sound mods that ask once per reflected ray), ElysiumAPI searched all of its sound transformers with a fresh stream to find the first one whose block list holds that block. The switch remembers the answer on the block until the transformer list or the block's tags change (another world, a tag reload) and gives ElysiumAPI's result the same transformer, so every block keeps exactly the same sounds; a transformer whose block list is of another kind than a tag or a plain list keeps ElysiumAPI's own search.

**Idea:** Collections Of Optimizations (elysiumapi.cacheSoundTransformers), idea text only

**Measured:** 164.6 -> 14.8 ns and 332 -> 57 bytes per block sound lookup with 5 transformers (Core Ultra 9 285K); 288,864 lookups over every block, 24 tag reloads and changing transformer lists: identical (144,388 checks).
