# Mahou Tsukai

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls for **Mahou Tsukai 1.20.1-v1.34.81** (mod id `mahoutsukai`): the Ripper's check on every living entity on every tick looks for its invisibility effect before it reads both hand items. One is a fix: a player who leaves while Insight Eyes show a target is no longer kept in memory for the rest of the game (in single player, together with the whole closed world). One is a gameplay fix that ships switched off: on a server, other players shown on your client no longer reset your Mystic Staff channelling slowdown. Three are trade-offs that ship switched off: your client skips the borrowed authority handler (in single player the integrated server pays for the extra side test), the per-frame entity set is built again only when the world's entities change (every entity add, remove and id change costs a little), and armour without NBT skips the projector enchantment lookup (armour with NBT, which is most worn armour, pays for the test). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mahoutsukai_all_entities_memo`](#mahoutsukai_all_entities_memo) | Mahou Tsukai 1.20.1-v1.34.81 | CLIENT | 1.0.49 | change |
| [`mahoutsukai_authority_client_skip`](#mahoutsukai_authority_client_skip) | Mahou Tsukai 1.20.1-v1.34.81 | CLIENT | 1.0.49 | change |
| [`mahoutsukai_insight_target_purge`](#mahoutsukai_insight_target_purge) | Mahou Tsukai 1.20.1-v1.34.81 | SERVER | 1.0.49 | fix |
| [`mahoutsukai_projector_enchant_precheck`](#mahoutsukai_projector_enchant_precheck) | Mahou Tsukai 1.20.1-v1.34.81 | CLIENT | 1.0.49 | change |
| [`mahoutsukai_ripper_effect_first`](#mahoutsukai_ripper_effect_first) | Mahou Tsukai 1.20.1-v1.34.81 | BOTH | 1.0.49 | opt |
| [`mahoutsukai_staff_sensitivity_local_only`](#mahoutsukai_staff_sensitivity_local_only) | Mahou Tsukai 1.20.1-v1.34.81 | CLIENT | 1.0.49 | change |

---

### mahoutsukai_ripper_effect_first

**Since:** 1.0.49 · **Target:** Mahou Tsukai 1.20.1-v1.34.81 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MahouRipperFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouRipperFirstMixin.java)

**Mahou Tsukai: the Ripper's living tick asks for its effect first.** Mahou Tsukai checks every living entity on every tick for the Ripper's invisibility effect, but reads both hand items and compares them with the Ripper before it looks at the effect, although nothing happens without the effect. With the switch an entity without the effect is passed over at once, and the Ripper's own user (the effect and the Ripper in both hands, where nothing happens either) is answered from one look at its hands; an entity with the effect and anything else in its hands runs the shipped check, which removes the effect.

**Idea:** Collections Of Optimizations (mahoutsukai.leanRipperTick), idea text only

With Collections Of Optimizations: COO's mahoutsukai.leanRipperTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Core Ultra 9 285K): 3,500 entities x 3 ticks on both sides (with and without the effect, every hand combination, remembered users), three users on one slot and 65 users at once: the same effect removals as the shipped handler in every tick. Per entity tick against Mahou Tsukai as shipped (medians of three fresh runs): no effect 7.8 -> 7.0 ns, the Ripper's own user 7.8-8.4 -> 7.2-7.8 ns, two users at once on one slot 13.5-14.1 -> 11.8-12.4 ns per pair, three 18.4-19.0 -> 17.4-17.6 ns; the shipped handler against itself stayed within 1.00

---

### mahoutsukai_authority_client_skip

**Since:** 1.0.49 · **Target:** Mahou Tsukai 1.20.1-v1.34.81 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`MahouAuthorityClientMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouAuthorityClientMixin.java)

**Mahou Tsukai: no borrowed authority work on the client.** Mahou Tsukai's borrowed authority handler looks up its capability on every living entity on every client tick, then does everything it does only on the server. With the switch the client returns at once; the server is unchanged.

**Trade-off** (off by default): the client side gains, but in single player the integrated server's side, where nothing is left out, pays for the extra side test. Per living entity tick against Mahou Tsukai as shipped: client 5.5-9.6 -> 4.6 ns; integrated server 5.5-9.7 -> 5.7-10.7 ns (0.91 to 1.00 of the shipped speed). Turn it on for a client that mostly plays on servers.

**Idea:** Collections Of Optimizations (mahoutsukai.skipClientAuthorityTick), idea text only

With Collections Of Optimizations: COO's mahoutsukai.skipClientAuthorityTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Core Ultra 9 285K): 2,000 entities on client and server levels, with and without the capability and its flag: the same motion, physics and flag state as the shipped handler; the times above are medians of three fresh runs with Forge's own capability lookup (Mahou Tsukai's provider alone and behind seven others)

**Ships switched off.** Set the key to `true` to use it.

---

### mahoutsukai_insight_target_purge

**Since:** 1.0.49 · **Target:** Mahou Tsukai 1.20.1-v1.34.81 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`MahouInsightMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouInsightMapMixin.java)

**Mahou Tsukai's Insight Eyes no longer keep players who left.** A player who logged out (or quit a single player world) while Insight Eyes showed a target stayed in the mod's player list for the rest of the game, keeping that player and, in single player, the whole closed world in memory. The entry now goes when the player leaves, and what is left goes when the server stops. Players still online see the same readouts as before.

**Idea:** Collections Of Optimizations (mahoutsukai.purgeInsightTargets), idea text only

**Measured:** offline on the real classes (Core Ultra 9 285K): a scripted session (targets shown and gone, a respawn, logouts with and without a target, a server stop): every answer for players still online the same; entries left afterwards 3 as shipped (the leak), 0 with the fix, and no departed player object still reachable. No per-tick cost: two event listeners (logout, server stop)

---

### mahoutsukai_staff_sensitivity_local_only

**Since:** 1.0.49 · **Target:** Mahou Tsukai 1.20.1-v1.34.81 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`MahouStaffSensitivityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouStaffSensitivityMixin.java)

**Mahou Tsukai: other players no longer reset your Mystic Staff sensitivity.** On a server, the client runs the "put the mouse sensitivity back" check of the Mystic Staff for every player it shows, every tick, so any player nearby who is not using a staff resets your channelling slowdown at once.

**Gameplay fix** (off by default): on the client only your own player can put your mouse sensitivity back; single player and the server behave as before.

**Idea:** Collections Of Optimizations (mahoutsukai.fixStaffSensitivity), idea text only

With Collections Of Optimizations: COO's mahoutsukai.fixStaffSensitivity makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Core Ultra 9 285K): 2,000 player ticks on client and server levels (your own player, other players, server players; with and without a staff; the tick counter at 0 and not): the same sensitivity resets as shipped except the 209 where another player shown on your client would have reset yours

**Ships switched off.** Set the key to `true` to use it.

---

### mahoutsukai_all_entities_memo

**Since:** 1.0.49 · **Target:** Mahou Tsukai 1.20.1-v1.34.81 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`MahouAllEntitiesRenderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouAllEntitiesRenderMixin.java), [`MahouAllEntitiesSpatialMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouAllEntitiesSpatialMixin.java), [`MahouEntityLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouEntityLookupMixin.java), [`MahouEntityIdMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouEntityIdMixin.java), [`MahouLevelEntitiesInvoker`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouLevelEntitiesInvoker.java), [`MahouGetterAdapterAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouGetterAdapterAccessor.java)

**Mahou Tsukai: its per-frame entity set is built only when the world's entities change.** Every frame Mahou Tsukai copies every entity of the client world into two new sets to look for its fae, staff beams and spatial circles. The switch hands out the set built last time while no entity was added, removed or renumbered since, which holds the same entities in the same order, so the same things are drawn. Exact variant: the renderers get one set object per change of the world's entity list instead of a new one per frame.

**Trade-off** (off by default): a frame with an unchanged entity list gets its set almost for free, but the bookkeeping costs every entity add and remove (the integrated server's too) and every entity id change a little. Against the game and Mahou Tsukai as shipped: per frame 13-15 us -> under 50 ns with 500 entities in view, 38-40 us -> about 10 ns with 1,500; per entity add + remove 15.5-18.4 -> 16.3-21.3 ns (0.86 to 0.95), per id change 2.6 -> 4.5 ns. Turn it on where many entities are in view.

**Idea:** Collections Of Optimizations (mahoutsukai.memoAllEntities), idea text only

With Collections Of Optimizations: COO's mahoutsukai.memoAllEntities makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): 2,000 random steps (adds, removes, moves, id changes in and out of the world, refused duplicates), 3 calls each, plus a second world with an entity whose class has its own hashCode: every answer equal to a fresh build (same entities, same order), the second world's sets never reused; the times above are medians of three fresh runs; with the entity list changed before every frame the frame cost stays within the shipped build's own spread (the bookkeeping alone is 4-5 ns per frame)

**Ships switched off.** Set the key to `true` to use it.

---

### mahoutsukai_projector_enchant_precheck

**Since:** 1.0.49 · **Target:** Mahou Tsukai 1.20.1-v1.34.81 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`MahouProjectorPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouProjectorPrecheckMixin.java), [`MahouEffectUtilProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouEffectUtilProbeMixin.java), [`MahouEnchantmentHelperProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouEnchantmentHelperProbeMixin.java), [`MahouItemStackProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouItemStackProbeMixin.java), [`MahouForgeItemStackProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouForgeItemStackProbeMixin.java), [`MahouForgeItemProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mahoutsukai_coo49/MahouForgeItemProbeMixin.java)

**Mahou Tsukai: the projector enchantment check skips armour without NBT.** For every living entity on every frame Mahou Tsukai asks each armour piece whether it carries its projector enchantment; for a piece without NBT the game builds an empty list and looks the enchantment up to answer "no". With the switch such a piece is answered "no" directly when its item and the enchantment lookup are the game's own (checked once at start-up and once per item type); items that report enchantments their own way, and packs where another mod changes the lookup, are asked as before.

**Trade-off** (off by default): armour without NBT is answered faster, but every piece with NBT (damaged or enchanted armour, which is most worn armour) pays for the test. Per living entity and frame against Mahou Tsukai as shipped: three pieces without NBT 28 -> 24 ns; three damaged pieces 36-44 -> 38-48 ns (0.92 to 0.95).

**Idea:** Collections Of Optimizations (mahoutsukai.leanProjectorEnchantScan), idea text only

With Collections Of Optimizations: COO's mahoutsukai.leanProjectorEnchantScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): 182 item classes x 4 kinds of stack (without NBT, empty, damaged, enchanted) plus items with their own enchantment lookup: the precheck's answer equals the shipped call's in all; the renderer itself asks the precheck once per armour piece; the times above are medians of three fresh runs

**Ships switched off.** Set the key to `true` to use it.
