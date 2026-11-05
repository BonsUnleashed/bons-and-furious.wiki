# Snuffles

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Snuffles 1.2.0.1** (mod id `snuffles`), both client-side. One is a fix: only the server regrows a sheared snuffle's fluff, so you no longer see, and try to shear, fluff that is not there while the server keeps the snuffle bald for its real 15 to 20 minutes. The other keeps the model's list of five body parts instead of building a new one for every snuffle in every frame. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`snuffles_fluff_regrow_server_only`](#snuffles_fluff_regrow_server_only) | Snuffles 1.2.0.1 | CLIENT | 1.0.49 | fix |
| [`snuffles_model_parts_reuse`](#snuffles_model_parts_reuse) | Snuffles 1.2.0.1 | CLIENT | 1.0.49 | opt |

---

### snuffles_fluff_regrow_server_only

**Since:** 1.0.49 · **Target:** Snuffles 1.2.0.1 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`SnuffleFluffRegrowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/snuffles_coo49/SnuffleFluffRegrowMixin.java)

**Snuffles show their fluff as the server has it.** A sheared snuffle regrows its fluff on a timer, and that timer also ran on the client's copy of every snuffle. The client's copy is never reset by shearing (shearing happens on the server), so after its first count-down it put the fluff back on the client the very next tick after every later shear, while the server kept the snuffle bald for its real 15 to 20 minutes: you saw (and tried to shear) fluff that was not there. Now only the server regrows fluff and the client shows what the server sends. Nothing changes on the server.

**Idea:** Collections Of Optimizations (snuffles.serverSideFluffRegrow), idea text only

With Collections Of Optimizations: COO's snuffles.serverSideFluffRegrow makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Snuffles 1.2.0.1 (Ryzen 9 3900X): 220 ticks with two shears: the client showed other fluff than the server on 80 ticks without the fix and on none with it; the server's copy was the same on all 220 ticks

---

### snuffles_model_parts_reuse

**Since:** 1.0.49 · **Target:** Snuffles 1.2.0.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SnuffleModelPartsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/snuffles_coo49/SnuffleModelPartsMixin.java)

**Snuffles: the model keeps its list of parts.** Every snuffle drawn asks the model for its body parts, and the model built a new list of the same five parts for every snuffle in every frame. The model now keeps the list and hands it out again while it holds the same five parts (a new list is built if a part ever changes). Exact variant: callers get the same unchanging list object each time instead of a new equal one; the parts, their order and the drawing are the same.

**Idea:** Collections Of Optimizations (snuffles.cacheModelParts), idea text only

With Collections Of Optimizations: COO's snuffles.cacheModelParts makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Snuffles 1.2.0.1 (Ryzen 9 3900X): 200 models with parts swapped in between: the same parts in the same order on every call; the part list plus the walk over it per snuffle drawn 19.35 -> 9.31 ns (56 -> 0 bytes)
