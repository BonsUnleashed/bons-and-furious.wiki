# L2 Library

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **L2 Library** (mod id `l2library`; the first two tested with the 2.5.1 builds that ship inside Ars Delight 1.2.2): the effect-icon pass returns at once for entities without client effects, and a fix keeps the other players' effect icons when one player stops seeing a mob. Since 1.0.49 the holders through which L2 mods read their entity and player data reuse each entity's capability handle instead of walking all of its capability providers (tested with 2.5.5), and the tracked-effect check answers from a set instead of walking the tag's whole list (the 2.5.1 build in Ars Delight; 2.5.5 is identical). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`l2library_capability_handles`](#l2library_capability_handles) | L2 Library 2.5.5 | BOTH | 1.0.49 | opt |
| [`l2library_effect_icon_fast_path`](#l2library_effect_icon_fast_path) | L2 Library 2.5.1-slim (inside Ars Delight 1.2.2) | CLIENT | 1.0.30 | opt |
| [`l2library_stop_tracking_noop`](#l2library_stop_tracking_noop) | L2 Library 2.5.1 (inside Ars Delight 1.2.2) | BOTH | 1.0.30 | fix |
| [`l2library_tracked_effect_memo`](#l2library_tracked_effect_memo) | L2 Library 2.5.1-slim (in Ars Delight 1.2.2; 2.5.5 identical) | BOTH | 1.0.49 | opt |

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

### l2library_capability_handles

**Since:** 1.0.49 · **Target:** L2 Library 2.5.5 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`L2GeneralHolderHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/L2GeneralHolderHandlesMixin.java), [`L2PlayerHolderHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/L2PlayerHolderHandlesMixin.java)

**L2 Library's capability holders reuse each entity's handle.** Every L2 mod reads its entity and player data through L2 Library's holders (L2 Hostility's traits per mob per tick and per name plate, every player holder per player per tick), and each read walks all of the entity's capability providers. For entities the answer is now kept in forge_capability_handle_layer's table and handed out again while the entity's capabilities are valid and unchanged; levels, chunks and items are asked as before, and so is the player holder's revive step.

**Idea:** Collections Of Optimizations (l2library.leanCapabilityResolve), idea text only; ours removes the walk

With Collections Of Optimizations: COO's l2library.leanCapabilityResolve makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a trait holder check and read 19.17 -> 7.73 ns (Core Ultra 9 285K, 25 other providers per entity); 93,775 asks identical, 73,477 shadow checks without a mismatch.

---

### l2library_tracked_effect_memo

**Since:** 1.0.49 · **Target:** L2 Library 2.5.1-slim (in Ars Delight 1.2.2; 2.5.5 identical) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ForgeRegistryTagContentsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2library_effects_c49/ForgeRegistryTagContentsMixin.java), [`TrackedEffectMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2library_effects_c49/TrackedEffectMemoMixin.java)

**L2 Library: tracked-effect checks without a walk over the tag.** Each time an effect is added to, removed from or runs out on any entity, on both sides, and for every effect when a player starts seeing an entity, L2 Library checks whether the effect is in its tracked-effects tag by walking the tag's whole list. The switch answers from a set built from that same list, rebuilt whenever Forge hands out a new list for the tag (a reload or a re-bind), so the answer is the same; effects that define their own equality, and tags of another kind, are walked as before.

**Idea:** Collections Of Optimizations (l2library.cacheTrackedEffects), idea text only

With Collections Of Optimizations: COO's l2library.cacheTrackedEffects makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 19,800 checks over 300 random tags (empty, unbound, re-bound), an effect with its own equality, a foreign tag and a missing effect, plus 1,600,000 checks on 8 threads: the same answers (19,805 checks, 0 failures); one check 26.9 -> 12.7 ns with 8 tagged effects, 102.9 -> 12.5 ns with 40 (9 rounds, interleaved, median).

**Fixed in 1.0.50.** This control looked up a method of an effect's class in a way that fails on a dedicated server when the class has a method that names a class only clients have, so the Ascension effect of Iron's Spells 'n Spellbooks could not be applied there. It now asks about that one method directly.
