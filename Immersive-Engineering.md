# Immersive Engineering

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Immersive Engineering 10.2.0-183** (mod id `immersiveengineering`). One is a client-side fix: machine sounds no longer pile up while you wear IE's earmuffs. The other, added in 1.1.1, makes the test whether a new mineral vein would cross an existing one ask only the veins near the chunk, filed in a grid, instead of going through every vein of the dimension, a list that grows with every generated chunk. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`ie_multiblock_sound_replaced`](#ie_multiblock_sound_replaced) | Immersive Engineering 10.2.0-183 | CLIENT | 1.0.30 | fix |
| [`immersiveengineering_vein_overlap_grid`](#immersiveengineering_vein_overlap_grid) | Immersive Engineering 10.2.0-183 | BOTH | 1.1.1 | opt |

---

### ie_multiblock_sound_replaced

**Since:** 1.0.30 · **Target:** Immersive Engineering 10.2.0-183 · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`MultiblockSoundMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ie_sound/MultiblockSoundMixin.java), [`SoundEngineReplacementMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ie_sound/SoundEngineReplacementMixin.java)

**Immersive Engineering machine sounds pile up under earmuffs.** Immersive Engineering's machines (crusher, diesel generator, arc furnace and others) restart their machine sound whenever they think it stopped. With IE's earmuffs on, the earmuffs swap in a muffled copy of the sound, the machine no longer recognises it as its own and starts a new one every tick, 20 per second per machine, until no sound channel is left and other sounds stop playing. The switch lets the machine recognise its muffled copy, so one muffled sound plays, as intended. Sounds that nothing swapped play exactly as before.

**Idea:** Immersive Engineering issue #6378, issue text only

**Measured:** offline, with the earmuffs' real muffled sound: 149 machine sounds after 149 ticks before, 1 after; 2,000 random machine runs behave tick for tick as without earmuffs

---

### immersiveengineering_vein_overlap_grid

**Since:** 1.1.1 · **Target:** Immersive Engineering 10.2.0-183 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ExcavatorVeinGridMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveengineering_veins/ExcavatorVeinGridMixin.java)

**Immersive Engineering: the test for crossing mineral veins asks a grid instead of every vein.** When a new chunk is generated, Immersive Engineering may start a mineral vein there. It first tests whether the new vein would cross an existing one by going through every vein of the dimension, inside one lock for all dimensions. Veins are never removed from that list, so the test costs more the more of the world has been generated. With the switch the veins are also filed in a grid of 64-block cells, and the test applies Immersive Engineering's own check only to the veins near the chunk (and to any vein with an unusual radius or position). Every vein that could cross the new one is near it, so the answer is the same; the random draws and the vein that is created are untouched. The grid follows the list: a vein Immersive Engineering adds is filed at once, and after any other change of the list (a world load, a command, another mod) the grid is built again.

**Idea:** ours

**Measured:** a dedicated server on a copy of the reference world's settings and saved data (no terrain), whose Immersive Engineering save data lists 578,000 mineral veins (57 MB, written again at every save while new chunks add veins); 430,382 of the veins are in the overworld. 1,867 tests looked at 8,036 veins in all where the scan goes through 789 million, and a run that also ran the scan every time got the same answer in all 1,867. Pregenerating three squares of 1,024 new chunks on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): 32.5 and 33.0 chunks/s with the switch (two runs) and 26.4 without it (+23 to +25 %), 210 instead of 225 ms of generation CPU per chunk. On a new world the list is short and there is little to gain.
