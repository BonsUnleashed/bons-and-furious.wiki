# Libraries, recipes and menus

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Fourteen controls added in 1.0.30 for shared libraries and smaller content mods: Almost Unified, Kiwi, Placebo, Pehkui, L2 Library, FancyMenu, CIT Reforged, Particular, Artifacts, Simply Swords, Regions Unexplored, Jaden's Nether Expansion and Dungeons Delight. Every target is optional.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`almostunified_duplicate_groups`](#almostunified_duplicate_groups) | Almost Unified 0.11.0 | BOTH | 1.0.29 | opt |
| [`artifacts_living_tick_order`](#artifacts_living_tick_order) | Artifacts 9.5.16 | BOTH | 1.0.28 | opt |
| [`citreforged_lazy_stack_caches`](#citreforged_lazy_stack_caches) | CIT Reforged 1.0.2 | BOTH | 1.0.30 | opt |
| [`dungeonsdelight_yam_single_add`](#dungeonsdelight_yam_single_add) | Dungeons Delight 1.2.10 | BOTH | 1.0.30 | fix |
| [`fancymenu_render_thread_state`](#fancymenu_render_thread_state) | FancyMenu 3.9.14 | CLIENT | 1.0.28 | opt |
| [`kiwi_manifest_lookup_index`](#kiwi_manifest_lookup_index) | Kiwi 11.8.28 | BOTH | 1.0.30 | opt |
| [`l2library_effect_icon_fast_path`](#l2library_effect_icon_fast_path) | L2 Library 2.5.1-slim (inside Ars Delight 1.2.2) | CLIENT | 1.0.30 | opt |
| [`l2library_stop_tracking_noop`](#l2library_stop_tracking_noop) | L2 Library 2.5.1 (inside Ars Delight 1.2.2) | BOTH | 1.0.30 | fix |
| [`netherexp_antidote_effect_guard`](#netherexp_antidote_effect_guard) | Jaden's Nether Expansion 2.3.5 | BOTH | 1.0.30 | fix |
| [`particular_chest_waterlogged_memo`](#particular_chest_waterlogged_memo) | Particular 1.2.7 | CLIENT | 1.0.30 | opt |
| [`pehkui_scale_tick_callbacks`](#pehkui_scale_tick_callbacks) | Pehkui 3.8.2 | BOTH | 1.0.28 | opt |
| [`placebo_enchantment_event_skip`](#placebo_enchantment_event_skip) | Placebo 8.6.3 | BOTH | 1.0.28 | opt |
| [`regionsunexplored_fuel_burn_memo`](#regionsunexplored_fuel_burn_memo) | Regions Unexplored 0.5.6+1.20.1 | BOTH | 1.0.30 | opt |
| [`simplyswords_config_unchanged_reuse`](#simplyswords_config_unchanged_reuse) | Simply Swords 1.56.0-1.20.1 | BOTH | 1.0.30 | opt |

---

### pehkui_scale_tick_callbacks

**Since:** 1.0.28 · **Target:** Pehkui 3.8.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ScaleUtilsTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/pehkui/ScaleUtilsTickMixin.java)

**Pehkui scale ticks without empty callback loops.** Pehkui ticks all 32 scale types of every entity every tick, and each tick handed a new lambda to the pre-tick and the post-tick callback list, although both lists are empty unless an addon registers a callback: about 64 objects per entity per tick. The lambda is now built, and the list walked, only when the list has callbacks; a non-empty list runs exactly as before, in the same order.

**Measured:** 32 -> 0 B per scale-type tick; 15-24 -> 9 ns once the call site is shared with other code, as in a full pack (no change in an isolated bench); 717,378 trace lines identical.


---

### artifacts_living_tick_order

**Since:** 1.0.28 · **Target:** Artifacts 9.5.16 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ArtifactEventsForgeTickOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/artifacts/ArtifactEventsForgeTickOrderMixin.java)

**Artifacts living-tick checks in a cheaper order.** Artifacts checks the kitty slippers and the umbrella for every living entity every tick. The slippers check scans the last attacker's whole Curios inventory before it tests whether the entity is a creeper, and the umbrella check runs a Curios lookup for every entity in water before the cheap glide tests. Both conditions are side-effect-free tests joined by "and", so the switch asks the cheap ones first: the creeper test first, the water and charm-of-sinking test last. Same branch, same attribute changes, same fall-distance reset.

**Measured:** 1,043,628 in-game checks of the reordered conditions against the original order, all identical (shadow mode, client session with about 510 mods); in the review-8 server profile the two handlers were 0.11% of the server thread.


---

### fancymenu_render_thread_state

**Since:** 1.0.28 · **Target:** FancyMenu 3.9.14 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`FancyMenuStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu/FancyMenuStateMixin.java)

**FancyMenu render state kept in a field on the render thread.** FancyMenu tracks the current scale, translation and rotation of every PoseStack through three ThreadLocals, updated on every push, pop, scale, translate and rotate of every model part, block entity, item and HUD element: thousands of ThreadLocal lookups per frame, nearly all on the render thread. On the render thread the value now lives in a plain field that takes over what the thread's ThreadLocal held; every other thread keeps the ordinary ThreadLocal. Every thread sees exactly the values and objects it saw before. Read once at start.

**Measured:** 26.8 -> 16.8 ns per push, translate and pop on the render thread with 200 other ThreadLocals live; 412,008 checks identical.


---

### placebo_enchantment_event_skip

**Since:** 1.0.28 · **Target:** Placebo 8.6.3 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`PlaceboEventFactoryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/placebo/PlaceboEventFactoryMixin.java)

**Placebo enchantment queries without an empty event.** Placebo routes every enchantment-level query of every item stack through a new event on Forge's event bus, so that mods such as Apotheosis can add levels. When nothing listens for that event, the post calls nobody and the answer is the value Placebo put in. The switch asks the bus's own listener list first and, when it is empty, returns that value (the all-enchantments query keeps its fresh map copy) without building or posting the event. A listener registered at any time is seen on the next query.

**Measured:** nothing listens in a pack of about 510 mods without Apotheosis: 45,065 queries skipped in a 5-minute client session, each identical to the posted event (shadow mode); Apotheosis listens, so with it the event is posted as before.


---

### almostunified_duplicate_groups

**Since:** 1.0.29 · **Target:** Almost Unified 0.11.0 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`DuplicateGroupsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/almostunified/DuplicateGroupsMixin.java), [`RecipeLinkAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/almostunified/RecipeLinkAccessor.java), [`CompareSettingsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/almostunified/CompareSettingsAccessor.java)

**Almost Unified: duplicate recipes are found without comparing every recipe with every other one.** After unifying, Almost Unified compares every changed recipe with every recipe of the same type to find duplicates (about 43,500 recipes here, so tens of millions of comparisons on each data load). Two recipes can only be duplicates when the fields it compares are the same and have equal values (and, for crafting recipes, when they make the same item), so each recipe now gets a short fingerprint of exactly that, and only recipes with the same fingerprint are compared, in the same order, with Almost Unified's own comparison. The same duplicates are found and removed, the same warnings are logged in the same order (crafting outputs are still read in Almost Unified's order), and the same error is raised where Almost Unified raises one.

**Measured:** offline on Almost Unified's own classes with this pack's 41,000 recipe files and three duplicate configs (incl. strict mode and sanitizing): 47,207 duplicate checks gave identical results, links, cached outputs, log lines and exceptions; with the pack's config 178 comparisons were left of 33.7 million. In this pack's profiles the duplicate pass was 6.3% of the dedicated server's startup thread (about 1 s; Almost Unified logs 2.3 s) and 1.4% of the client's world load (about 0.8 s; logged 1.7 s), and it repeats on every /reload.


---

### citreforged_lazy_stack_caches

**Since:** 1.0.30 · **Target:** CIT Reforged 1.0.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CitLazyCachesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/citreforged/CitLazyCachesMixin.java)

**CIT Reforged builds its item caches on first use.** CIT Reforged is normally a client mod; on a server that also has it installed, the switch works there too. CIT Reforged gives every item stack four small caches (item, armor, elytra and enchantment textures) the moment the stack is created, including the many stacks that are copied, used for recipes or tooltips and never drawn. The switch creates each cache the first time CIT Reforged asks for it, exactly as CIT Reforged creates it, so drawn items look the same and stacks that are never drawn cost less.

**Idea:** HTP CIT Resewn Optimizer (Fabric), idea text only

**Measured:** creating an item stack 56.6 -> 39.7 ns and 424 -> 312 bytes, copying one 159 -> 119 ns; 122,472 checks over every way of creating a stack identical; the caches were 0.2-0.5% of all client memory allocation in this pack


---

### kiwi_manifest_lookup_index

**Since:** 1.0.30 · **Target:** Kiwi 11.8.28 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`KiwiManifestLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/module_resources/KiwiManifestLookupMixin.java)

**Kiwi module manifests found without searching every jar.** When the game starts, Kiwi asks for a "&lt;mod>.kiwi.json" file for every installed mod; only two mods ship one. Each question makes Forge ask all ~530 jars, during the part of startup that runs one mod at a time (about 1.7 s in the our own recording). Now the top folder of every jar is listed once and the questions read that list. Kiwi gets exactly the same files (or the same "none"); jars cannot change while the game runs, and anything the list cannot answer exactly is still asked directly.

**Idea:** lazyyyyy (faster Kiwi manifest finding), idea text only

**Measured:** offline on Forge's own class loader over this pack's 506 jars, 66,640 checks identical; Kiwi's 606 lookups 441-614 -> 37-52 ms (one-time listing set-up about 50 ms).


---

### particular_chest_waterlogged_memo

**Since:** 1.0.30 · **Target:** Particular 1.2.7 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`ChestBubbleWaterloggedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/state_memo/ChestBubbleWaterloggedMixin.java), [`EnderChestBubbleWaterloggedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/state_memo/EnderChestBubbleWaterloggedMixin.java)

**Particular: chests remember whether their block state is waterlogged.** Particular's soul-sand bubbles check every chest and ender chest in loaded chunks on every client tick, and the first thing they ask is whether the chest's block state is waterlogged. Nearly every chest is dry, so that one question is the whole cost, and with FerriteCore it goes through a hash lookup of the state's properties each time. A block state never changes, so the answer is now remembered per state (the few chest states in use) and the remembered answer is the very value the state gives. Everything else Particular does is unchanged.

**Idea:** our own (found in our own 1.0.26 profile: Particular's chest handler, 0.20-0.48% of the client main thread).

**Measured:** offline on the real classes with FerriteCore's state map and Particular's handlers: 9.6 -> 4.7 ns per chest (2.0x), 254 -> 238 ns when other block-state work runs in between (1.06x), no allocation; 3.7 million answers identical over every block state of the game, also from six threads at once and for states without the property.


---

### dungeonsdelight_yam_single_add

**Since:** 1.0.30 · **Target:** Dungeons Delight 1.2.10 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`YamSingleAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dungeonsdelight_c2/YamSingleAddMixin.java)

**Dungeons Delight: a Monster Yam's summoned zombie is added to the world once on Hard, not twice.** On Hard difficulty the Monster Yam added each rotten zombie it summons to the world a second time. The second attempt can never succeed, but it still ran every mod's "entity joined the world" handlers again for a zombie that was already there (and the add hooks of mods such as Cupboard, Radium and Valkyrien Skies), and then logged "UUID of added entity already exists". The second attempt is now skipped when the first one added that zombie; if the first one was refused, the second still runs as before. Below Hard nothing changes.

**Measured:** offline: the Monster Yam's own tick routes its two adds through the fix in order; over 256 summon loops (every first-add outcome, Hard and not, switch on and off) the second add was skipped exactly after a successful first add.


---

### l2library_effect_icon_fast_path

**Since:** 1.0.30 · **Target:** L2 Library 2.5.1-slim (inside Ars Delight 1.2.2) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EffectIconFastPathMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2library_c2/EffectIconFastPathMixin.java)

**L2 Library: the effect-icon pass returns at once for entities without client effects.** After every living entity is drawn, every frame (GeckoLib entities included), L2 Library looked the entity's client effect capability up, checked its "ClientOnly" tag, looked the same capability up a second time and went through its effect map, and only then found that there was nothing to draw. The map only fills when the server sends a tracked effect, which this pack never does. Now the first lookup also checks the map, and when it is empty the pass ends there: nothing was going to be drawn in that case, so the result is the same. An entity with effects goes through L2's code as before. The one difference inside the game is that the second, identical capability lookup is not made for such an entity; capability lookups only read (all 443 in this pack were checked), so nothing can notice. -Dbons_and_furious.l2libraryEffectIconFastPath.shadow=true lets L2's code run every time and checks that the second lookup gives the same capability with an empty map (for testing).

**Measured:** offline on L2's own classes and Forge's capability dispatcher, 6,000 entity states with and without the capability, effects, client render effects and the ClientOnly tag: the same icons, outcome and provider calls, except the skipped second lookup; 24.5 -> 16.3 ns per drawn entity with no other capabilities, 74 -> 50 ns to 102 -> 45 ns with eight other capabilities attached, 0 bytes either way (median of 9 rounds).


---

### l2library_stop_tracking_noop

**Since:** 1.0.30 · **Target:** L2 Library 2.5.1 (inside Ars Delight 1.2.2) · **Side:** BOTH · **Kind:** fix

**Mixin:** [`StopTrackingNoopMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2library_fix_c2/StopTrackingNoopMixin.java)

**L2 Library: when one player stops seeing a mob, the other players no longer lose its effect icons.** L2 Library shows some mob effects to nearby players. When a player stopped tracking a mob, it sent "this effect ended" for each such effect to the mob's viewers, but Forge has already taken the leaving player off that list by then, so the message only reached the players who still see the mob, and their game wrongly dropped the effect. The message is no longer sent: the leaving player never received it anyway, the others keep the correct state, and a player who comes back into range still gets the effects. In this pack no mod marks effects for L2 Library to show, so nothing changes here; it matters for packs with L2 content mods.

**Measured:** offline on L2 Library's own class: with a shown effect the original goes on to send the message and the fixed handler returns; without one both do nothing; Forge's order (player removed, then the event) is pinned by the switch's fingerprints.


---

### netherexp_antidote_effect_guard

**Since:** 1.0.30 · **Target:** Jaden's Nether Expansion 2.3.5 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`AntidoteEffectGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/netherexp_c2/AntidoteEffectGuardMixin.java)

**Nether Expansion: an antidote whose stored effect is malformed or no longer exists no longer throws.** An antidote stores the id of its effect. If that id is malformed, or names an effect that is not registered (for example from a mod that was removed), drawing the item, its tooltip and drinking it all threw an error, the first one every frame. Such an antidote is now treated as having no effect, which is the answer the item already gives for an antidote without one: it is drawn in its custom or default colour, shows no effect line and applies nothing. Every antidote with a valid effect works exactly as before.

**Measured:** offline on Nether Expansion's own class: every registered effect (also as "Awkward" and with a custom colour) gave the same effect, colour and item data; 8,026 malformed, unknown and random ids made the original throw and the fixed method answer "no effect".


---

### regionsunexplored_fuel_burn_memo

**Since:** 1.0.30 · **Target:** Regions Unexplored 0.5.6+1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`FurnaceBurnTimesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/regionsunexplored_c2/FurnaceBurnTimesMixin.java), [`ItemFuelMemoSlotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/regionsunexplored_c2/ItemFuelMemoSlotMixin.java)

**Regions Unexplored: an item's fuel burn time is looked up once, then repeated for that item.** Forge asks every fuel listener for every non-empty stack whose burn time anyone wants: JEI's fuel list goes through the whole ingredient list on every world join, and furnaces, hoppers and other mods ask again. Regions Unexplored's listener compared the item with 422 of its own items each time (a registry lookup per comparison, all 422 for any item that is not one of them). The first time an item is asked about, the listener now runs unchanged while its burn-time calls are recorded (none for most items, two for the painted slabs: 300, then 150); later events for that item make the same calls in the same order. The listener reads nothing but the item, and its own items are fixed once the game has registered them, so every event ends with the same burn time and the same cancellation; a run that throws is not remembered. The answer is kept on the item itself (one field per item), so items are told apart exactly as the listener's own comparisons do.

**Measured:** on Regions Unexplored's own class, 5.0 us and 12.9 KB of garbage per event (2.1 us / 6.5 KB with plain vanilla item lookups) became 7-10 ns and 0 bytes (median of 9 alternating rounds, 42,780 events each); 386,324 checks against the untransformed class (2,139 items x 10 entry states, exceptions, 8 threads) and 358,499 shadow comparisons matched. In game the listener was about 0.5 s of the client thread at every JEI start.


---

### simplyswords_config_unchanged_reuse

**Since:** 1.0.30 · **Target:** Simply Swords 1.56.0-1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ConfigFetchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_c2/ConfigFetchMixin.java)

**Simply Swords: a config file whose bytes have not changed is not parsed again.** Every Simply Swords config value read (on every hit, every tick while a Magiblade is held, every Wildfire effect tick, for every runic sword in an inventory) read its json5 file, parsed all of it with Gson and converted every entry, and each entry of the wrong kind threw an exception that was caught and dropped (29 per float read of runic_effects). The file is still read on every call, so an edit is seen at once; when its bytes are the same as the last time, the values that run stored are stored again (or left as they are when nothing else was stored since) instead of reading, parsing and converting again. A changed file is read, parsed and converted by Simply Swords' own code exactly as before; missing, empty, unreadable or broken files run the original code and print the same errors. Calls are serialized, which also stops the client and server threads from writing Simply Swords' shared value tables at the same time.

**Measured:** on Simply Swords' own class with the pack's files, a float read from unique_effects took 119 us instead of 259 us and 7 KB instead of 104 KB of garbage, runic_effects 129 us instead of 233 us (3 KB instead of 59 KB), general 132 us instead of 174 us (median of 9 alternating rounds; the rest is the file read itself); 46,001 checks against the untransformed class (40,000 calls with 100 file edits, return values, printed output and the value tables in order).
