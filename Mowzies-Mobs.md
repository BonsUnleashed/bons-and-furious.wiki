# Mowzie's Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twelve controls for **Mowzie's Mobs 1.7.3** (mod id `mowziesmobs`): its capabilities are kept on the entity instead of being looked up three times per tick (since 1.0.46 with the value itself), and since 1.0.45 its camera-shake search walks no entity sections while nothing shakes. Since 1.0.49 each living entity gets one set of Mowzie's freezing, damage and ability data instead of two (the second was never read, but was built, walked by every capability lookup and saved), Ferrous Wroughtnaut chambers compute each terrain column once per placement try, and on the client the sun effects reuse their render state, the Umvuthana layers skip the bones they do not draw on, swinging chains work their render matrix out once per update, and without a shader pack an Elokosa's fully transparent transform glow leaves no vertices to store, sort and upload. Four are trade-offs that ship switched off: Umvuthana and Elokosa followers keep the leader they found instead of searching again, which can keep a leader for a while after the search would have lost it; the Sculptor's chain swings with a coarser simulation; and an idle boss sends its boss-music stop once instead of every tick, which in one case can leave the music playing. Of the 1.0.49 controls, three are for 1.8.2, three for 1.7.3 and four for both builds. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mowziesmobs_boss_music_stop_once`](#mowziesmobs_boss_music_stop_once) | Mowzie's Mobs 1.7.3 (1.8.2 the same calls) | SERVER | 1.0.49 | change |
| [`mowziesmobs_capability_attach_dedupe`](#mowziesmobs_capability_attach_dedupe) | Mowzie's Mobs 1.7.3 (1.8.2 identical) | BOTH | 1.0.49 | opt |
| [`mowziesmobs_capability_handles`](#mowziesmobs_capability_handles) | Mowzie's Mobs 1.7.3 | BOTH | 1.0.28 | opt |
| [`mowziesmobs_chain_rotation_hoist`](#mowziesmobs_chain_rotation_hoist) | Mowzie's Mobs 1.8.2 | CLIENT | 1.0.49 | opt |
| [`mowziesmobs_chamber_column_memo`](#mowziesmobs_chamber_column_memo) | Mowzie's Mobs 1.7.3 | SERVER | 1.0.49 | opt |
| [`mowziesmobs_dynamic_chain_substep_cap`](#mowziesmobs_dynamic_chain_substep_cap) | Mowzie's Mobs 1.7.3 | CLIENT | 1.0.49 | change |
| [`mowziesmobs_effect_render_state_memo`](#mowziesmobs_effect_render_state_memo) | Mowzie's Mobs 1.7.3 and 1.8.2 | CLIENT | 1.0.49 | opt |
| [`mowziesmobs_elokosa_blank_transform_skip`](#mowziesmobs_elokosa_blank_transform_skip) | Mowzie's Mobs 1.8.2 | CLIENT | 1.0.49 | opt |
| [`mowziesmobs_elokosa_leader_reuse`](#mowziesmobs_elokosa_leader_reuse) | Mowzie's Mobs 1.8.2 | BOTH | 1.0.49 | change |
| [`mowziesmobs_shake_scan_presence_gate`](#mowziesmobs_shake_scan_presence_gate) | Mowzie's Mobs 1.7.3 | CLIENT | 1.0.45 | opt |
| [`mowziesmobs_umvuthana_layer_bone_test`](#mowziesmobs_umvuthana_layer_bone_test) | Mowzie's Mobs 1.7.3 and 1.8.2 | CLIENT | 1.0.49 | opt |
| [`mowziesmobs_umvuthana_leader_cache`](#mowziesmobs_umvuthana_leader_cache) | Mowzie's Mobs 1.7.3 | BOTH | 1.0.49 | change |

---

### mowziesmobs_capability_handles

**Since:** 1.0.28 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CapabilityHandlerLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityHandlerLookupMixin.java), [`CapabilityHandlerValueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityHandlerValueMixin.java), [`CapabilityProviderStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityProviderStateAccessor.java), [`LivingEntityCapabilityHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/LivingEntityCapabilityHandlesMixin.java)

**Mowzie's Mobs capabilities kept on the entity.** Mowzie's Mobs asks every living entity for its frozen, living and ability capabilities three times per tick, and the client again per rendered entity, each time walking the entity's capability providers twice. The first answer is now kept on the entity with the provider set it came from, and handed out while the entity's capabilities are valid, the provider set is the same object and the answer has not been invalidated. That is the very object the walk returns. Since 1.0.46 the kept entry also holds the value itself, so Mowzie's whole lookup is answered from it (Mowzie's own checks still run first), and an ask that found nothing is kept as well: the ability capability, which only players have, no longer walks every mob's providers every tick. Mod entities with their own getCapability, and anything else, ask the entity as before. -Dbons_and_furious.mowziesmobsCapabilityHandles.values=false keeps the 1.0.28 form; ...mowziesmobsCapabilityHandles.shadow=true checks every answer against a real lookup (for testing).

**Measured:** on real classes with ModernFix's dispatcher and 25 providers per mob, 40.3 -> 12.0 ns per lookup (1.0.44's form: 32.1), with cold caches 252 -> 71 ns (1.0.44's form: no gain); 281,169 checks identical, shadow 107,515 checks, 0 mismatches (Ryzen 9 5900X).

**Fixed in 1.0.46.** From 1.0.28 to 1.0.42 one rule of this control did not cover every kept answer: an entity class whose own `getCapability` answers Mowzie's capabilities depending on its state could get a kept answer where Mowzie's Mobs would have asked again. No mod in the reference pack has such an entity class. Since 1.0.46 the rule covers every answer.

---

### mowziesmobs_shake_scan_presence_gate

**Since:** 1.0.45 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`MowziesShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_shake_gate/MowziesShakeGateMixin.java)

**Mowzie's Mobs: the camera-shake search walks no entity sections while nothing shakes.** Every frame Mowzie's Mobs looks for its camera-shake entities within 20 blocks of the player. vanilla_entity_class_count_layer now counts them; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera is moved exactly as before.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option mowziesmobs.cacheCameraShakeScan changes the same search. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 471 ns and 792 bytes per frame with 300 mobs around, 14 ns and 72 bytes with the switch (Core Ultra 9 285K).

---

### mowziesmobs_chain_rotation_hoist

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.8.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GeckoChainRotationHoistMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs182_client_c49/GeckoChainRotationHoistMixin.java)

**Mowzie's Mobs swinging chains work their render matrix out once.** Each frame a swinging chain of a Mowzie's Mobs creature (such as the Elokosa's tail) asks the renderer for its model matrix once for every bone of the chain, inverting and multiplying the same two matrices every time. With the switch on a chain update works that matrix out for its first bone and gives every later bone a copy of it, so every bone ends up exactly where it did before. Mowzie's Mobs 1.7.3 has another chain, and there the switch does nothing.

**Idea:** Collections Of Optimizations (mowziesmobs.hoistChainRenderMatrix), idea text only

With Collections Of Optimizations: COO's mowziesmobs.hoistChainRenderMatrix makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.8.2 (Core Ultra 9 285K): 20,000 random chains of 1 to 12 bones gave the same bone matrices and flags with the switch on and off; one update of a 6-bone chain 360 -> 335 ns.

---

### mowziesmobs_elokosa_blank_transform_skip

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.8.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ElokosaBlankTransformMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs182_client_c49/ElokosaBlankTransformMixin.java)

**Mowzie's Mobs Elokosa skips its invisible transform pass.** Every Elokosa draws its whole model a second time each frame for its transform glow, into the translucent buffer, also while that glow is fully transparent and draws nothing. With the switch on, while the glow's opacity is exactly 0 and no shader pack is in use, that second pass still runs but the vertices it makes are not kept, so they are not stored, sorted and uploaded for nothing. Mowzie's Mobs 1.7.3 has no such layer, and there the switch does nothing. Exact variant: the fully transparent glow's vertices are left out of the translucent buffer.

**Idea:** Collections Of Optimizations (mowziesmobs.skipBlankElokosaTransform), idea text only

With Collections Of Optimizations: COO's mowziesmobs.skipBlankElokosaTransform makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.8.2 (Core Ultra 9 285K): 60,000 layer renders made the same buffer requests and second passes with the switch on and off, the vertices left out exactly on the 26,133 at opacity 0 without a shader pack; one Elokosa's transparent second pass 61.9 -> 32.1 microseconds.

---

### mowziesmobs_chamber_column_memo

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`ChamberColumnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_c49/ChamberColumnsMixin.java)

**Mowzie's Mobs Wroughtnaut chambers compute each terrain column once.** Each try to place a Ferrous Wroughtnaut chamber asks the world generator for full-height terrain columns on a grid and along four walks from every grid point, many of them for the same spot. Within one try each spot's column is now computed once and handed to the later requests; it is the same column, so the chamber lands in the same place.

**Idea:** Collections Of Optimizations (mowziesmobsWorldgen.shareChamberColumns), idea text only

With Collections Of Optimizations: COO's mowziesmobsWorldgen.shareChamberColumns makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.7.3 and 1.8.2 (Ryzen 9 3900X): 240 tries on vanilla overworld terrain over 20 seeds found the same spot and turn with the switch on and off; columns per try 159.3 -> 74.3, one try 380 -> 167 ms in that test world.

---

### mowziesmobs_umvuthana_leader_cache

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** BOTH · **Kind:** change

**Mixin:** [`UmvuthanaFollowerLeaderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_c49/UmvuthanaFollowerLeaderMixin.java)

**Mowzie's Mobs Umvuthana followers keep the leader they found.** An Umvuthana follower finds its leader by listing every entity of the leader's kind in a 64-block cube around it, and the followers a player calls up do that twice every tick. With the switch on a follower keeps the leader it found and answers it again while that leader is still in the world, still carries the leader's id and is still inside that cube.

**Trade-off** (off by default): a leader in a part of the world that has stopped updating its creatures (or across a Valkyrien Skies ship) can stay a follower's leader for a while after Mowzie's own search would have lost it.

**Idea:** Collections Of Optimizations (mowziesmobs.cacheUmvuthanaLeader), idea text only

With Collections Of Optimizations: COO's mowziesmobs.cacheUmvuthanaLeader makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.7.3 and 1.8.2 (Ryzen 9 3900X): 24,000 calls in 400 random worlds gave the same leader as the search every time with the whole world loaded; one call with 300 mobs near 6,788 ns, 7,184 bytes -> 21 ns, 0 bytes.

**Ships switched off.** Set the key to `true` to use it.

---

### mowziesmobs_elokosa_leader_reuse

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.8.2 · **Side:** BOTH · **Kind:** change

**Mixin:** [`ElokosaFollowerLeaderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_c49/ElokosaFollowerLeaderMixin.java)

**Mowzie's Mobs Elokosa followers keep the leader they found.** An Elokosa follower finds its leader by listing every entity of the leader's kind in a 64-block cube around it, and its leaping uses that for every block it considers. With the switch on a follower keeps the leader it found and answers it again while that leader is still in the world, still carries the leader's id and is still inside that cube.

**Trade-off** (off by default): a leader in a part of the world that has stopped updating its creatures (or across a Valkyrien Skies ship) can stay a follower's leader for a while after Mowzie's own search would have lost it.

**Idea:** Collections Of Optimizations (mowziesmobs.reuseKnownLeader), idea text only

With Collections Of Optimizations: COO's mowziesmobs.reuseKnownLeader makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.8.2 (Ryzen 9 3900X): 24,000 calls in 400 random worlds gave the same leader as the search every time with the whole world loaded; one call with 300 mobs near 6,577 ns, 7,184 bytes -> 21 ns, 0 bytes.

**Ships switched off.** Set the key to `true` to use it.

---

### mowziesmobs_effect_render_state_memo

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.7.3 and 1.8.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`MMRenderTypeStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_client_c49/MMRenderTypeStateMixin.java)

**Mowzie's Mobs sun effects reuse their render state.** Mowzie's Mobs draws its sun strikes, solar beams, supernovas and solar flares with render types it builds anew on every call: a texture part, a state builder and a whole render state for the same texture each time. The first call for a texture now runs Mowzie's own code and keeps the render state it made; later calls make their new render type from that state with the game's own factory, so every call still gets a new render type and the effects draw as before. Exact variant: the render types of one texture share one render state object instead of each holding an equal copy.

**Idea:** Collections Of Optimizations (mowziesmobs.cacheEffectRenderTypes), idea text only

With Collections Of Optimizations: COO's mowziesmobs.cacheEffectRenderTypes makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.7.3 and 1.8.2 (Ryzen 9 3900X): 20,000 calls over 12 textures gave render types with the same name, state, format, size, flags and outline with the switch on and off (39,976 more compared one by one); a call 47.0 -> 25.3 ns, 360 -> 104 bytes.

---

### mowziesmobs_umvuthana_layer_bone_test

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.7.3 and 1.8.2 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`UmvuthanaArmorLayerScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_client_c49/UmvuthanaArmorLayerScanMixin.java), [`UmvuthanaSunLayerScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_client_c49/UmvuthanaSunLayerScanMixin.java), [`UmvuthiSunLayerScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_client_c49/UmvuthiSunLayerScanMixin.java)

**Mowzie's Mobs Umvuthana layers skip the bones they do not draw on.** Each frame the Umvuthana mask layer and the Umvuthana and Umvuthi sun layers run for every bone of the model, and for each bone save the render position, move it to the bone's pivot and restore it, although they draw on one or two bones only. For the other bones those three steps are now left out; the layers' own tests and buffer requests still run, and the three steps together leave the render position exactly as it was. Nothing is drawn differently.

**Idea:** Collections Of Optimizations (mowziesmobs.leanLayerBoneScan), idea text only

With Collections Of Optimizations: COO's mowziesmobs.leanLayerBoneScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.7.3 and 1.8.2 (Ryzen 9 3900X): 30,000 random bones through the three layers gave the same buffer requests, exceptions and render position with the switch on and off; a bone the mask layer does not draw on 27.0 -> 6.7 ns, 148 -> 0 bytes.

---

### mowziesmobs_dynamic_chain_substep_cap

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`GeckoDynamicChainSubstepMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_client_c49/GeckoDynamicChainSubstepMixin.java)

**Mowzie's Mobs swinging chains simulate fewer substeps.** The swinging chain on the Sculptor's model is simulated in 10 substeps every frame, each moving every link. With the switch on a chain update runs at most the value's substeps.

**Trade-off** (off by default): the chain swings with a coarser simulation, so its links sit slightly elsewhere than with Mowzie's ten substeps.

**Value:** most substeps per chain update, default 4 (COO's default), range 1-64

**Idea:** Collections Of Optimizations (mowziesmobs.dynamicChainSubstepCap), idea text only

With Collections Of Optimizations: COO's mowziesmobs.dynamicChainSubstepCap makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's Mobs 1.7.3 (Ryzen 9 3900X): one update of a 12-link chain 6,487 -> 2,861 ns and 19,136 -> 8,336 bytes with 4 substeps (links at most 0.012 blocks from ten substeps' positions), 4,964 -> 2,295 ns with 2 (0.023 blocks).

**Ships switched off.** Set the key to `true` to use it.

---

### mowziesmobs_capability_attach_dedupe

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.7.3 (1.8.2 identical) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MowzieAttachDedupeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs_attach_c49/MowzieAttachDedupeMixin.java)

**Mowzie's Mobs: one set of capabilities per entity instead of two.** Mowzie's Mobs attaches its freezing, damage and ability data to every living entity twice, from two listeners under different names. Every lookup of that data only ever reaches the first set, but the second set is still built for every living entity, walked by every capability lookup of any mod and saved with the entity. The switch leaves the second listener out when Mowzie's own first set is already attached; in any other case it runs as before. Exact variant: entity saves no longer carry the unused second set (mowziesmobs:living_cap and frozen_cap, for players also player_cap and ability_cap), which only ever held default values; older saves still load.

**Idea:** Collections Of Optimizations (mowziesmobs.dedupeCapabilityAttach), idea text only

With Collections Of Optimizations: COO's mowziesmobs.dedupeCapabilityAttach makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 4 entity kinds in 4 listener setups: every Mowzie capability answers the same object, saves differ only by the unused tags, an older save loads (74 checks, 0 failures); per living entity attaching and one lookup 716.6 -> 509.4 ns and 1,864 -> 1,376 bytes, a lookup of another mod's capability 21.57 -> 14.18 ns, a save 652.6 -> 555.0 ns and 1,545 -> 889 bytes (7 child-JVM rounds each, median).

---

### mowziesmobs_boss_music_stop_once

**Since:** 1.0.49 · **Target:** Mowzie's Mobs 1.7.3 (1.8.2 the same calls) · **Side:** SERVER · **Kind:** change

**Mixin:** [`MowzieBossMusicStopOnceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/boss_music_c49/MowzieBossMusicStopOnceMixin.java)

**Mowzie's Mobs: an idle boss sends its boss-music stop event once instead of every tick.** Every tick a Mowzie's boss with boss music sends a play event to the players tracking it while it can play its music, and a stop event otherwise, so an idle boss sends 20 stop events a second to each of them. With the switch on, a stop is sent once, the first time after the boss was loaded or after a play; every play is sent as before. A client stops the music only while it is playing for that boss, and only a play starts it, so the repeated stops did nothing there.

**Trade-off** (off by default): a player whose own boss-music option is off at the moment of that one stop and turned back on while the boss stays idle keeps hearing the music until the boss plays again, dies or is unloaded.

**Idea:** Collections Of Optimizations (mowziesmobs.bossMusicPacketInterval), idea text only

With Collections Of Optimizations: COO's mowziesmobs.bossMusicPacketInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mowzie's own boss class, the same 200-boss model as the Cataclysm switch: the same music state on every client every tick, 45 % of all messages left out; the check costs 6.0 ns per tick (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
