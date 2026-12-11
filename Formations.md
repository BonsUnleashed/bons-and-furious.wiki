# Formations

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Formations 1.0.4** (mod id `formations`), the library of Formations Nether and Formations Overworld: a trade-off that ships switched off lets each structure attempt look at the biomes at every height it could stand at before it searches for a place, and ends the attempt at once when none of them is allowed. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`formations_structure_biome_first`](#formations_structure_biome_first) | Formations 1.0.4 | BOTH | 1.1.0 | change |

---

### formations_structure_biome_first

**Since:** 1.1.0 · **Target:** Formations 1.0.4 · **Side:** BOTH · **Kind:** change

**Mixins:** [`PiecedStructureBiomeFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/formations_biome_first/PiecedStructureBiomeFirstMixin.java), [`SimpleStructureBiomeFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/formations_biome_first/SimpleStructureBiomeFirstMixin.java)

**Formations: structures look at their biome before they search for a place.** Formations (the library of Formations Overworld and Formations Nether) picks a spot for each structure attempt and then searches for a height: five ground-height queries and five whole-column reads. Only after that does Minecraft test whether the structure's biome is at that spot. A structure set tries its structures one after another in the same chunk (Formations Nether: 18, Formations Overworld: 27), and most of them allow only a few biomes, so most searches end in a biome the structure does not allow. With the switch the biome is asked first, at every height the structure could stand at, with the lookup the biome test makes; when no height has an allowed biome the attempt ends at once with the result the biome test would have given. Otherwise the search runs as before.

**Trade-off** (off by default): the extra biome lookups change which of two biomes the game picks where their climate values tie exactly, so at such rare spots a structure or a biome can come out differently than in a world generated without the switch (the game's own choice at such ties already depends on which chunks a thread generated before).

**Idea:** ours

**Measured:** in a Nether square of 576 chunks in this pack (about 520 mods, Tectonic terrain, C2ME) (with Formations Nether) on an otherwise idle Ryzen 9 3900X (12 cores, 32 GB): Formations tried 1,103 placements and the switch skipped 714 of them; recorded with JFR, Formations' placement search fell from 6.9 % to 4.9 % of the Nether's world-generation worker time (the attempts in one chunk share their column reads, so the first attempt that is kept still pays for them). A run that checked every stub found, in 1,104 Nether and 373 overworld attempts, 0 skipped attempts whose stub the biome test would have kept and 0 stubs outside their predicted column and heights.

**Ships switched off.** Set the key to `true` to use it.

**Fixed in 1.1.2.** A world-generation thread that outlives a world (C2ME's workers, single player) kept the biome source, climate sampler and biomes of the last closed world. They are now forgotten when the server stops.
