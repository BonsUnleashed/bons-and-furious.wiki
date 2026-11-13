# Duplicationless

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Duplicationless 1.20.1-1.2.1** (mod id `duplicationless`): it keeps, for every dimension, maps of the entities in each chunk and section, updated whenever an entity joins, leaves or crosses into another chunk or section, even when no mod ever asks them (Fluidium, which brings it into most packs, never does). It is a trade-off that ships switched off: with it on, a dimension's maps are only built when a mod first asks about that dimension, with a one-time pause of about 4 ms per 1,000 entities, and their answers can differ from the shipped maps in a few edge cases, which its section lists. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`duplicationless_lazy_tracker`](#duplicationless_lazy_tracker) | Duplicationless 1.20.1-1.2.1 | BOTH | 1.0.49 | change |

---

### duplicationless_lazy_tracker

**Since:** 1.0.49 · **Target:** Duplicationless 1.20.1-1.2.1 · **Side:** BOTH · **Kind:** change

**Mixin:** [`LazyTrackerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/duplicationless_coo49/LazyTrackerMixin.java)

**Duplicationless: its entity maps are kept only for dimensions a mod asks about.** Duplicationless keeps, for every dimension, maps from chunk and section to the entities there, updated on every entity join, leave and chunk or section crossing. Other mods can ask those maps; when none does (Fluidium, which brings Duplicationless into most packs, never asks), that bookkeeping is work for nothing. With the switch on nothing is kept for a dimension until a mod first asks about it; that first question builds the dimension's maps from the entities the world holds (a one-time pause of about 4 ms per 1,000 entities) and from then on they are kept as Duplicationless keeps them.

**Trade-off** (off by default): in the tick of a dimension's first question the answers already include that tick's joins, leaves and moves (Duplicationless shows them from the next tick); and the shipped maps lose an entity whose chunk stops being tracked and keep one removed in a chunk that was never tracked, while a map built at the first question lists the entities the world holds at that moment. Nothing is saved or sent.

**Idea:** Collections Of Optimizations (duplicationless.lazyEntityTracker), idea text only

With Collections Of Optimizations: COO's duplicationless.lazyEntityTracker makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Duplicationless' own tracker and the game's own entity sections, 1,000 entities: 786 ns and 466 bytes -> 434 ns and 210 bytes per entity move across sections (the move itself included); 300 random worlds, 130,248 questions after the first: the same answers as the shipped tracker apart from the two differences above (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
