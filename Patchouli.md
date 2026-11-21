# Patchouli

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Patchouli 1.20.1-84.1-FORGE** (mod id `patchouli`): the question of which guide book the item in your main hand belongs to, asked on every frame for the "open the book" hint and by item tooltips, is answered from an index of the loaded books' items instead of comparing the item with every loaded book in turn. The index is rebuilt whenever Patchouli loads or replaces a book, so the answer is always the same book, or none. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`patchouli_book_item_prefilter`](#patchouli_book_item_prefilter) | Patchouli 1.20.1-84.1-FORGE | BOTH | 1.0.49 | opt |

---

### patchouli_book_item_prefilter

**Since:** 1.0.49 · **Target:** Patchouli 1.20.1-84.1-FORGE · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PatchouliBookLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/patchouli_books/PatchouliBookLookupMixin.java), [`PatchouliBookRegistryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/patchouli_books/PatchouliBookRegistryMixin.java)

**Patchouli finds the guide book of a held item from an index.** Every frame Patchouli asks which guide book the item in your main hand is (for its "open the book" hint), and item tooltips ask too: it compares the item with every loaded book, one after the other (13 books in this pack). The switch keeps the loaded books' items in an index, so an item that belongs to no book is answered at once and a book's item is checked only against its own books, in the same order and with the same comparison. Each book's item is still read for the first time exactly where Patchouli's own loop would read it, and the index is rebuilt whenever Patchouli loads or replaces a book, so the answer is always the same book, or none.

**Idea:** Collections Of Optimizations (patchouli.cacheBookItemLookup), idea text only

With Collections Of Optimizations: COO's patchouli.cacheBookItemLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 164.6 -> 21.6 ns per lookup with 13 books, half of the lookups with an empty hand (Ryzen 9 3900X); 30,019 checks over random books and items, books whose item fails to load, emptied book stacks and a replaced book: identical.
