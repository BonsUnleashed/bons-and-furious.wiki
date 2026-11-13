# L2 Hostility

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **L2 Hostility 2.5.19** (mod id `l2hostility`): its checks for a worn curio (tested with Curios API 5.14.1) leave out a search whose answer was thrown away, and use tag keys that are already kept. Since 1.0.49 its trait tick reuses each entity's capability handle instead of walking all of its capability providers, and trait attribute bonuses that are already applied with the same values are not applied again, so the attribute is not worked out again and sent to nearby players each time. A trade-off that ships switched off lets the name plates of hidden mobs test the hovered mob directly: about 30 times faster for mobs off the crosshair, about 5 percent slower for the mobs the look ray crosses. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`l2hostility_capability_handles`](#l2hostility_capability_handles) | L2 Hostility 2.5.19 | BOTH | 1.0.49 | opt |
| [`l2hostility_curio_check_lean`](#l2hostility_curio_check_lean) | L2 Hostility 2.5.19 with Curios API 5.14.1 | BOTH | 1.0.45 | opt |
| [`l2hostility_name_plate_hover_direct`](#l2hostility_name_plate_hover_direct) | L2 Hostility 2.5.19 (L2 Library 2.5.x) | CLIENT | 1.0.49 | change |
| [`l2hostility_trait_attribute_unchanged_skip`](#l2hostility_trait_attribute_unchanged_skip) | L2 Hostility 2.5.19 | SERVER | 1.0.49 | opt |

---

### l2hostility_curio_check_lean

**Since:** 1.0.45 · **Target:** L2 Hostility 2.5.19 with Curios API 5.14.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CurioCompatLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2hostility/CurioCompatLeanMixin.java)

**L2 Hostility curio checks skip unused work.** L2 Hostility asks whether an entity wears a given curio on many events (traits, curses, rings, several times per hit). Each ask ran a full first-match search over every curio slot and threw the answer away, then built a new resource location and looked up the interned tag key again for every slot type. Now the thrown-away search is left out when it can only read (Curios' own inventory classes, no slot-count change pending; otherwise it runs as before), and the slot tag keys come from curios_tag_predicate_keys' kept keys, the very key objects the lookup returns. Answers, exceptions (bad slot ids) and every other call stay the same.

**Idea:** Collections Of Optimizations (l2hostility.leanCurioItemCheck), idea text only; the pending-update condition: ours

With Collections Of Optimizations (tested 5.1): its option l2hostility.leanCurioItemCheck changes the same curio check. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on L2 Hostility's own class with Curios' real inventory classes (Core Ultra 9 285K), 6,000 inventories x items identical against the unmodified class on each side; a 10-type / 20-slot inventory 367 -> 165 ns and 528 -> 48 bytes per check (item not worn), 390 -> 174 ns (item worn in the last type).

---

### l2hostility_capability_handles

**Since:** 1.0.49 · **Target:** L2 Hostility 2.5.19 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`L2HostilityTickHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/L2HostilityTickHandlesMixin.java)

**L2 Hostility's trait tick reuses each entity's capability handle.** L2 Hostility asks every living entity every tick for its trait data, a walk over all of the entity's capability providers that finds nothing on players and other entities without traits. The answer is now kept in forge_capability_handle_layer's table (the "has none" answer too) and handed out again while the entity's capabilities are valid and unchanged.

**Idea:** Collections Of Optimizations (l2hostility.skipTraitlessCapLookup), idea text only

With Collections Of Optimizations: COO's l2hostility.skipTraitlessCapLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the trait tick of a mob without traits 79.18 -> 27.61 ns (Core Ultra 9 285K, 25 other providers per entity); 93,687 asks identical, 30,826 shadow checks without a mismatch.

---

### l2hostility_trait_attribute_unchanged_skip

**Since:** 1.0.49 · **Target:** L2 Hostility 2.5.19 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`L2TraitAttributeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2hostility_coo49/L2TraitAttributeMixin.java)

**L2 Hostility: trait attributes already applied with the same values are not applied again.** L2 Hostility's traits set their attribute bonuses through one helper that removes the mob's modifier and adds a new one, and some traits call it again and again with the same values (Fallen Traits' Daywalker and Nightcrawler about once a second, also at 0). Each call marks the attribute changed twice: its value is worked out again, players nearby are sent the attribute, and Apothic Attributes posts its change events. With the switch a call whose modifier is already there with the same name, amount and operation returns at once, as the helper does for a mob without that attribute; every other call runs as shipped. Exact variant: re-applying an unchanged modifier no longer marks the attribute changed (no recompute, no attribute packet, no change events), and the mob keeps its old modifier object, equal in every field.

**Idea:** Collections Of Optimizations (fallentraits.skipUnchangedDayNightModifiers), idea text only

**Measured:** offline on L2 Hostility's own helper (Ryzen 9 3900X): 3,000 twin mobs and 120,000 calls (71,544 of them unchanged) gave the same modifiers, the same permanent and temporary sets and the same attribute values bit for bit; an unchanged call 133.5 -> 36.1 ns and 200 -> 32 bytes (15 interleaved rounds, median).

---

### l2hostility_name_plate_hover_direct

**Since:** 1.0.49 · **Target:** L2 Hostility 2.5.19 (L2 Library 2.5.x) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`NamePlateHoverMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2hostility_plate_c49/NamePlateHoverMixin.java)

**L2 Hostility: name plates of hidden mobs test the hovered mob directly.** For an invisible mob with traits, or for every such mob with L2 Hostility's "show only when hovered" option, the level and trait lines are drawn only while the mob is under the crosshair, and to learn that L2 Hostility searches every entity along the look ray, every frame, for every such mob. The switch first checks whether the look ray crosses that one mob's box at all (the same box and ray the search uses) and answers "not hovered" at once when it does not; otherwise, and for the mob under the crosshair, the search runs as before. Name plates show exactly when they did. It stands aside when another mod changes that ray search.

**Trade-off** (off by default): a mob off the crosshair is checked about 30 times faster (207 -> 6.3 ns), but every mob the look ray does cross (the one under the crosshair, and any standing in line behind it or crammed into one spot within reach) is checked about 5 percent slower, so a crowd right in front of you costs a little more.

**Idea:** Collections Of Optimizations (l2hostility.namePlateSightPerTick), idea text only

With Collections Of Optimizations: COO's l2hostility.namePlateSightPerTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** against L2 Library's unmodified trace (stock; Ryzen 9 3900X, Ryzen 9 3900X, 40 other entities near, 12 interleaved rounds, median): a mob off the crosshair 207 -> 6.3 ns; the hovered mob 0.85 to 1.07 of stock in four runs, about 5 percent slower. Offline, 40,000 random traces (mobs on, near and far from the look ray, box edges a billionth of a block from it and around the test's margin, the player itself, a mob no longer in the level, every reach, the crosshair on the mob or elsewhere) give the same answer and the same profiler counts.

**Ships switched off.** Set the key to `true` to use it.
