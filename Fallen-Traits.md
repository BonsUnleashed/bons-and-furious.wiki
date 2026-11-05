# Fallen Traits

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **Fallen Traits 1.0.0** (mod id `fallen_traits`): the Fury of the Infernal, the Law of Scale and the Titan's Heart stop removing and re-adding attribute bonuses that did not change, the Yggdrasil Root builds its slot list only when it can use it, its clone and disabled-trait checks no longer create empty ForgeData on entities, and hurt mobs no longer get Rage Glove and Hand of Creation streak records that nothing reads. Three are trade-offs that ship switched off: heals look for Devourers only near mobs known to have the trait (a Devourer that has not ticked since it got the trait or was loaded takes no heals until it does), Infernal mobs path and pick new non-player targets within 256 blocks instead of a follow range raised by 2,048 blocks, and creature sizes are worked out once per tick while the world is drawn, so a size change can show up to a tick late. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`fallentraits_devourer_index`](#fallentraits_devourer_index) | Fallen Traits & Relics 1.0.0 | SERVER | 1.0.49 | change |
| [`fallentraits_infernal_follow_range_cap`](#fallentraits_infernal_follow_range_cap) | Fallen Traits & Relics 1.0.0 | SERVER | 1.0.49 | change |
| [`fallentraits_relic_modifier_unchanged_skip`](#fallentraits_relic_modifier_unchanged_skip) | Fallen Traits & Relics 1.0.0 | SERVER | 1.0.49 | opt |
| [`fallentraits_render_scale_frame_memo`](#fallentraits_render_scale_frame_memo) | Fallen Traits & Relics 1.0.0 | CLIENT | 1.0.49 | change |
| [`fallentraits_root_slot_list_lazy`](#fallentraits_root_slot_list_lazy) | Fallen Traits & Relics 1.0.0 | SERVER | 1.0.49 | opt |
| [`fallentraits_unset_persistent_data_skip`](#fallentraits_unset_persistent_data_skip) | Fallen Traits & Relics 1.0.0 | SERVER | 1.0.49 | opt |
| [`fallentraits_unused_streak_reset_skip`](#fallentraits_unused_streak_reset_skip) | Fallen Traits & Relics 1.0.0 | SERVER | 1.0.49 | opt |

---

### fallentraits_devourer_index

**Since:** 1.0.49 · **Target:** Fallen Traits & Relics 1.0.0 · **Side:** SERVER · **Kind:** change

**Mixins:** [`FtDevourerIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtDevourerIndexMixin.java), [`FtDevourerHealGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtDevourerHealGateMixin.java)

**Fallen Traits: heals look for Devourers only near mobs known to have the trait.** Fallen Traits lets a mob with the Devourer trait take the heals of the creatures around it: on every heal of any player or mob (natural regeneration included) it searches every living entity in a box of the Devourer radius times the highest trait level and asks each one for its traits. Devourers are rare, so nearly every search finds none. With the switch every mob that has the trait is remembered when its trait data ticks (and forgotten when it loses the trait, dies or unloads), and a heal searches as before only when one of those mobs is in the same level and inside the box; otherwise the heal goes through, as when the search finds no Devourer.

**Trade-off** (off by default): a Devourer that has not ticked since it got the trait or was loaded takes no heals until its next tick.

**Idea:** Collections Of Optimizations (fallentraits.indexDevourers), idea text only

With Collections Of Optimizations: COO's fallentraits.indexDevourers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fallen Traits' own heal handler with L2 Hostility's trait data (Ryzen 9 3900X): 3,000 twin worlds (Devourers ticked or not, in another level, removed, far away, other mobs with trait data): the search ran exactly when a remembered Devourer met the box; 471 heals were taken by a Devourer as shipped, and the outcome and every Devourer's health and absorption were identical except 68 heals that only a Devourer that had not ticked yet could take; a heal next to 300 mobs and no Devourer 14.76 -> 0.011 us and 4,704 -> 80 bytes (15 interleaved rounds, median).

**Ships switched off.** Set the key to `true` to use it.

---

### fallentraits_infernal_follow_range_cap

**Since:** 1.0.49 · **Target:** Fallen Traits & Relics 1.0.0 · **Side:** SERVER · **Kind:** change

**Mixins:** [`FtInfernalPathMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtInfernalPathMixin.java), [`FtInfernalTargetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtInfernalTargetMixin.java)

**Fallen Traits: Infernal mobs path and pick targets within 256 blocks.** The Infernal trait raises a mob's follow range by 2,048 blocks. The game sizes every path search by the follow range, so each path of an Infernal mob first looks up about 66,000 chunks, and its search for new non-player targets covers a box 4,097 blocks wide. With the switch an Infernal mob's follow range counts as at most 256 blocks for its path searches and for picking new non-player targets; other mobs are not touched.

**Trade-off** (off by default): an Infernal mob's path toward a target farther than 256 blocks ends at the closest point it reaches and is searched again from there, and it no longer picks new non-player targets beyond 256 blocks; keeping a target, targeting players and the trait's own chase of far players keep the full range.

**Idea:** Collections Of Optimizations (fallentraits.clampInfernalFollowRange), idea text only

**Measured:** offline on the game's own path and target code with L2 Hostility's trait helper (Ryzen 9 3900X): 2,000 mobs (Infernal or not, follow ranges 16 to 2,048): the path range, its chunk region and the target search box follow min(range, 256) exactly for the 1,599 Infernal mobs above 256 and stay unchanged for every other mob; one path of an Infernal mob 72.9 -> 4.07 us and 66,564 -> 1,156 chunk lookups (9 interleaved rounds, median; the harness answers every chunk lookup at once).

**Ships switched off.** Set the key to `true` to use it.

---

### fallentraits_relic_modifier_unchanged_skip

**Since:** 1.0.49 · **Target:** Fallen Traits & Relics 1.0.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`FtRelicModifierMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtRelicModifierMixin.java)

**Fallen Traits: relics no longer re-apply attribute bonuses that did not change.** The Fury of the Infernal, the Law of Scale and the Titan's Heart set their attribute bonuses on every curio tick of their wearer: each one removes its modifier and adds it again, even when nothing changed, which marks health, armour, attack speed, movement speed and the other attributes changed twice per tick (players are sent the attributes each time, and Apothic Attributes posts its change events). With the switch a bonus that is already there with the same name, amount and operation is left as it is; removals and real changes run as before. Exact variant: re-applying an unchanged bonus no longer marks the attribute changed (no recompute, no attribute packet, no change events), and the wearer keeps its old modifier object, equal in every field.

**Idea:** Collections Of Optimizations (fallentraits.skipUnchangedRelicModifiers), idea text only

With Collections Of Optimizations: COO's fallentraits.skipUnchangedRelicModifiers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fallen Traits' own relics (Ryzen 9 3900X): 2,000 twin pairs and 80,000 calls on the three relics (32,768 left out, every removal run as shipped) gave the same modifiers, the same permanent and temporary sets and the same attribute values bit for bit; a Titan's Heart tick with three unchanged bonuses 326.8 -> 97.9 ns and 432 -> 96 bytes (15 interleaved rounds, median; a second run 373.7 -> 107.5 ns).

---

### fallentraits_render_scale_frame_memo

**Since:** 1.0.49 · **Target:** Fallen Traits & Relics 1.0.0 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`FtRenderScaleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtRenderScaleMixin.java), [`FtScaleMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtScaleMemoMixin.java), [`FtWorldRenderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtWorldRenderMixin.java), [`FtClientTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtClientTickMixin.java)

**Fallen Traits: creature sizes are worked out once per tick while the world is drawn.** Fallen Traits works out the size of every living creature on screen (from its traits, its saved size levels and its size attribute) each time a renderer asks, one or more times per frame. With the switch, while the world is drawn, each creature's size is worked out once per creature tick and reused for the rest of that tick; hitboxes, eye height, other threads and the inventory preview always get it fresh.

**Trade-off** (off by default): a size change shows on screen up to one tick (a twentieth of a second) late.

**Idea:** Collections Of Optimizations (fallentraits.cacheRenderScale), idea text only

With Collections Of Optimizations: COO's fallentraits.cacheRenderScale makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fallen Traits' own size code (Ryzen 9 3900X): 3,000 random scripts of ticks, input changes and frames: every call outside drawing and every first call of a tick equals the live size, later calls in the tick repeat it (8,627 of 40,936 differed from the live size, each after a change inside that tick), the inventory preview stays 1; a size read while drawing 51.8 -> 4.5 ns and 16 -> 0 bytes (15 interleaved rounds, median).

**Ships switched off.** Set the key to `true` to use it.

---

### fallentraits_root_slot_list_lazy

**Since:** 1.0.49 · **Target:** Fallen Traits & Relics 1.0.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`FtRootSlotListMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtRootSlotListMixin.java)

**Fallen Traits: the Yggdrasil Root builds its slot list only when it can use it.** Every tick the Yggdrasil Root asks L2 Hostility for a new list of its wearer's equipment slots and curio slots (Curios' inventory, every equipped stack), but it reads the list only when it starts unsealing, to look for a sealed item. With the switch the list is left out when it would change nothing: while unsealing is under way and Curios has no pending slot update, or when no equipment slot holds a sealed item and Curios can tell for certain that no curio slot holds one either. Building the list only reads, so the result is the same.

**Idea:** Collections Of Optimizations (fallentraits.skipIdleRootSlotList), idea text only

With Collections Of Optimizations: COO's fallentraits.skipIdleRootSlotList makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fallen Traits' own root with L2 Hostility's real slot helper and Curios' real inventory classes (Ryzen 9 3900X): 3,000 twin worlds (sealed items in equipment or curio slots or none, pending slot updates, a foreign slot handler, no inventory, unsealing under way or due) gave the same root data, equipment, curio stacks and pending flags after the tick (1,472 ticks changed their world, identically), and the decision equals a brute-force reference in every world; an idle root tick with 3 curio slot types 455.0 -> 96.7 ns and 600 -> 32 bytes (15 interleaved rounds, median).

---

### fallentraits_unset_persistent_data_skip

**Since:** 1.0.49 · **Target:** Fallen Traits & Relics 1.0.0 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`FtPersistentDataAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtPersistentDataAccessor.java), [`FtClonePeekMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtClonePeekMixin.java), [`FtWrathPeekMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtWrathPeekMixin.java)

**Fallen Traits: clone and disabled-trait checks no longer create empty entity data.** Every tick Fallen Traits checks every living entity's extra saved data (ForgeData) for its clone flag, and every mob with L2 Hostility's trait data for disabled traits; the first check of an entity creates an empty ForgeData compound, which the entity then keeps and saves. With the switch an entity without ForgeData is answered with one shared empty compound that nothing writes to, so no empty ForgeData is created; entities that have it are read as before. An entity class with its own data method is still asked through that method. Exact variant: entities that nothing else writes ForgeData to no longer save an empty ForgeData tag.

**Idea:** Collections Of Optimizations (fallentraits.skipUnsetPersistentData), idea text only

With Collections Of Optimizations: COO's fallentraits.skipUnsetPersistentData makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fallen Traits' own handlers (Ryzen 9 3900X): 6,000 twin entities (no ForgeData, an empty one, other keys, clones with a lifetime, a class with its own data method) through the clone tick, damage and death handlers and the trait restore: the same outcome and data, 715 entities kept no empty ForgeData; against Fallen Traits' own clone check 5.62 -> 5.42, 5.69 -> 5.43 and 5.71 -> 5.46 ns per call in three separate runs (15 interleaved rounds each, median; two identical arms 1.000 and 0.999).

---

### fallentraits_unused_streak_reset_skip

**Since:** 1.0.49 · **Target:** Fallen Traits & Relics 1.0.0 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`FtStreakMarkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtStreakMarkMixin.java), [`FtStreakResetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtStreakResetMixin.java), [`FtStreakStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fallentraits_coo49/FtStreakStateMixin.java)

**Fallen Traits: hurt mobs no longer get relic streak records nothing reads.** Each time any living entity is hurt, Fallen Traits resets its Rage Glove and Hand of Creation hit streaks in the entity's cache: that makes two new streak records for every mob that is hurt, although only the wearer of those relics ever reads them, and a relic's next read replaces them anyway. With the switch the reset runs only for entities whose streak a relic has read; for the others it is left out (the first time, the entity's cache is still made the way the reset makes it). A relic's next read then gets the same fresh streak as before. Exact variant: the cache of an entity that never used either relic holds one marker entry instead of two streak records that nothing reads.

**Idea:** Collections Of Optimizations (fallentraits.skipUnusedStreakReset), idea text only

With Collections Of Optimizations: COO's fallentraits.skipUnusedStreakReset makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fallen Traits' own hurt handler and relics with Fallen Lib's own entity cache (Ryzen 9 3900X): 3,000 twin scripts, 22,489 steps (hurts with and without damage, Rage Glove and Hand of Creation hits, another mod's first use of the cache with either cache type) gave the same streaks, answers and cache types, and 742 streak records that nothing read were not made; a hurt of a mob that never used either relic 23.05 -> 5.21 ns (15 interleaved rounds, median; a second run 23.80 -> 5.20 ns).
