# Extra Hostile Neural Networks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Extra Hostile Neural Networks 1.2.2 (with Hostile Neural Networks 5.3.3 for one control)** (mod id `extrahnn`): Extra Data Model items keep the model ids they have parsed instead of parsing every stored id again on each look (their icon on every frame, names and tooltips, the Ultimate Simulation Chamber every tick). One is a trade-off that ships switched off: an item draws at most its first four stored models (adjustable), so the creative tab entry, which stores every data model, stops drawing one entity per model on every frame, while items made with the merger hold four models and look as before. One is a gameplay fix that ships switched off: the Ultimate Simulation Chamber no longer sets its multiplier as the base drop count of Hostile Neural Networks' own data models, which until the next datapack reload changed what every Simulation Chamber, recipe page and tooltip shows and makes. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`extrahnn_rendered_model_cap`](#extrahnn_rendered_model_cap) | Extra Hostile Neural Networks 1.2.2 | CLIENT | 1.0.49 | change |
| [`extrahnn_stored_models_memo`](#extrahnn_stored_models_memo) | Extra Hostile Neural Networks 1.2.2 | BOTH | 1.0.49 | opt |
| [`extrahnn_ultimate_chamber_base_drop_copy`](#extrahnn_ultimate_chamber_base_drop_copy) | Extra Hostile Neural Networks 1.2.2 (with Hostile Neural Networks 5.3.3) | SERVER | 1.0.49 | change |

---

### extrahnn_rendered_model_cap

**Since:** 1.0.49 · **Target:** Extra Hostile Neural Networks 1.2.2 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`ExtraModelRenderCapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/extrahnn_coo49/ExtraModelRenderCapMixin.java)

**Extra Hostile Neural Networks: data model items draw at most a few model entities.** An Extra Data Model item draws a live entity for every data model it stores, in four corners of the icon (the fifth model and up land on the third corner). The creative tab entry stores every data model in the game, so that one icon draws one entity per model on every frame it is visible (creative menu, recipe viewers).

**Trade-off** (off by default): an item that stores more models than the value draws only its first models; the extra entities, which were drawn on top of the third one, disappear. Items made with the merger hold four models and look as before with the default.

**Value:** models drawn per item, default 4 (COO's default), range 0-1024 (0 draws every model)

**Idea:** Collections Of Optimizations (extrahnn.renderedModelCap), idea text only

With Collections Of Optimizations: COO's extrahnn.renderedModelCap makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the creative tab entry (all 67 data models of Hostile Neural Networks 5.3.3) draws 4 model entities per frame instead of 67; with values 4, 2 and 0 the entity is drawn exactly for the models below the value (every model with 0) and every other step of the item renderer is the same (1,326 checks, 0 failures)

**Ships switched off.** Set the key to `true` to use it.

---

### extrahnn_stored_models_memo

**Since:** 1.0.49 · **Target:** Extra Hostile Neural Networks 1.2.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ExtraStoredModelsMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/extrahnn_coo49/ExtraStoredModelsMemoMixin.java)

**Extra Hostile Neural Networks: data model items keep their parsed model ids.** Every look at an Extra Data Model item (its icon on every frame, its name in every slot and tooltip, the Ultimate Simulation Chamber every tick) parses each stored model id string again (splitting it and checking every character) before it looks the model up in Hostile Neural Networks' model registry. The switch keeps the parsed id of each id string and hands it out again; the lookups and everything else run as before, and a stack without stored models never reaches the parse. A parsed id is a value made from the string alone and the registry finds the model by that value, so the answer is the same.

**Idea:** Collections Of Optimizations (extrahnn.cacheStoredModels), idea text only

With Collections Of Optimizations: COO's extrahnn.cacheStoredModels makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 30,000 random reads (new, tagless, copied and empty stacks, the creative tab list, lists edited in place or replaced, removed tags, invalid ids) give the same models in the same order, the same errors and an unchanged tag (60,016 checks, 0 failures; shadow mode: 89,331 kept ids, 0 mismatches); against the unmodified Extra Hostile Neural Networks class an item with 4 models 562.9 -> 177.5 ns and 792 -> 280 bytes per read, the creative tab entry (67 models) 7,995.0 -> 2,240.5 ns and 10,728 -> 2,152 bytes, an empty, tagless or model-less stack the same (19.7, 19.4, 27.3 ns); an id seen for the first time costs one more lookup, once (measured with the id cache full, the worst case: 4 new ids 1,297.1 -> 1,354.6 ns) (Ryzen 9 3900X, 12 interleaved rounds, median)

---

### extrahnn_ultimate_chamber_base_drop_copy

**Since:** 1.0.49 · **Target:** Extra Hostile Neural Networks 1.2.2 (with Hostile Neural Networks 5.3.3) · **Side:** SERVER · **Kind:** change

**Mixin:** [`UltimateChamberBaseDropMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/extrahnn_coo49/UltimateChamberBaseDropMixin.java)

**Extra Hostile Neural Networks: the Ultimate Simulation Chamber leaves the data models alone.** When an Ultimate Simulation Chamber finishes a run, it sets the chamber's multiplier as the count of each model's base drop on Hostile Neural Networks' own copy of the model, so until the next datapack reload every Simulation Chamber, recipe page and tooltip shows and makes that count instead of the model's.

**Gameplay fix** (off by default): the chamber sets the count on a copy, so the data models keep their own base drop counts and the chamber makes the same items; its free-space check then counts the model's own base drop, as it already does for prediction drops.

**Idea:** Collections Of Optimizations (extrahnn.fixSharedBaseDrop), idea text only

With Collections Of Optimizations: COO's extrahnn.fixSharedBaseDrop makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 3,000 random chambers (two runs each, multipliers 1, 4, 8 and 16, outputs that fill empty slots or grow stacks): the shipped code changed the models' base drop counts in 2,999, the fix in none, and the chamber's ten slots and the model item came out identical (12,008 checks, 0 failures)

**Ships switched off.** Set the key to `true` to use it.
