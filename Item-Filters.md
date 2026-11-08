# Item Filters

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Item Filters 2001.1.0-build.53** (mod id `itemfilters`): tag filters use the tag key they already hold instead of turning it into text and parsing it again on every check. FTB Quests runs such checks for every item task. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`itemfilters_tag_key_reuse`](#itemfilters_tag_key_reuse) | Item Filters 2001.1.0-build.53 | BOTH | 1.0.45 | opt |

---

### itemfilters_tag_key_reuse

**Since:** 1.0.45 · **Target:** Item Filters 2001.1.0-build.53 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`TagDataVerifiedKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/itemfilters/TagDataVerifiedKeyMixin.java), [`TagFilterItemMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/itemfilters/TagFilterItemMixin.java)

**Item Filters tag filters keep their tag.** A tag filter already holds its tag as a parsed tag key, yet every check turns that key back into text, parses the text into a new resource location, validates it and asks the game's tag table for the key it started from. FTB Quests runs this for every item task against your inventory, storage and sorting mods for every item they move. Now the check uses the key the filter holds. It is the very key the parse would return (the same object), the empty-stack, AIR and lazy-load steps run in the same order, and odd cases (no tag stored, a bad stored tag, keys set by other mods) run the original check, so every answer and every error is the same.

**Idea:** Collections Of Optimizations (itemfilters.cacheTagFilterKeys), idea text only; using the held key: ours

With Collections Of Optimizations (tested 5.1): its option itemfilters.cacheTagFilterKeys reuses the same tag key. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Item Filters' own classes (Core Ultra 9 285K), 704,274 checks identical against the unmodified class (68 stored values, 1,255 items); filter 91.8 -> 23.2 ns and 193 -> 0 bytes per check, filterItem 88.5 -> 22.0 ns.
