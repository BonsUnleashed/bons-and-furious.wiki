# Bosses, mobs and model libraries

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Fourteen controls added in 1.0.30 for creature and boss mods and the libraries they draw their models with: Alex's Mobs, Mowzie's Mobs, Mutant Monsters, Critters and Companions, Bosses of Mass Destruction, FD Bosses, Legendary Monsters, Ribbits, SlashBlade: Resharped, Citadel and Lionfish API. Every target is optional. The older creature controls are on [[Mobs animation and AI]].

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`alexsmobs_crow_scan_palette_check`](#alexsmobs_crow_scan_palette_check) | Alex's Mobs 1.22.9 | BOTH | 1.0.30 | opt |
| [`alexsmobs_partner_min_scan`](#alexsmobs_partner_min_scan) | Alex's Mobs 1.22.9 | BOTH | 1.0.30 | opt |
| [`bomd_block_cache_presence`](#bomd_block_cache_presence) | Bosses of Mass Destruction 1.1.2 | BOTH | 1.0.30 | opt |
| [`citadel_model_vertices`](#citadel_model_vertices) | Citadel 2.6.1 | CLIENT | 1.0.28 | opt |
| [`crittersandcompanions_red_panda_gate`](#crittersandcompanions_red_panda_gate) | Critters and Companions 2.3.5 (Minecraft 1.20.1) | BOTH | 1.0.30 | opt |
| [`fdbosses_phase_sphere_local_only`](#fdbosses_phase_sphere_local_only) | FD Bosses 3.1.0.3 (Minecraft 1.20.1) | CLIENT | 1.0.30 | fix |
| [`fdbosses_spawner_presence_gate`](#fdbosses_spawner_presence_gate) | FD Bosses 3.1.0.3 (Minecraft 1.20.1) | BOTH | 1.0.30 | opt |
| [`legendary_monsters_camera_null_guard`](#legendary_monsters_camera_null_guard) | Legendary Monsters 2.2.2 | CLIENT | 1.0.30 | fix |
| [`lionfishapi_fluid_walk_scan`](#lionfishapi_fluid_walk_scan) | Lionfish API 2.8 (3.0 has the same check) | BOTH | 1.0.30 | opt |
| [`lionfishapi_model_vertices`](#lionfishapi_model_vertices) | LionfishAPI 3.0 (L_Ender's Cataclysm) | CLIENT | 1.0.28 | opt |
| [`mowziesmobs_capability_handles`](#mowziesmobs_capability_handles) | Mowzie's Mobs 1.7.3 | BOTH | 1.0.28 | opt |
| [`mutantmonsters_empty_shoulder_skip`](#mutantmonsters_empty_shoulder_skip) | Mutant Monsters 8.0.7 | BOTH | 1.0.30 | opt |
| [`ribbits_performer_absent_guard`](#ribbits_performer_absent_guard) | Ribbits 3.0.2 | BOTH | 1.0.30 | fix |
| [`slashblade_motion_update_memo`](#slashblade_motion_update_memo) | SlashBlade: Resharped 1.9.65 | CLIENT | 1.0.30 | opt |

---

### mowziesmobs_capability_handles

**Since:** 1.0.28 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CapabilityHandlerLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityHandlerLookupMixin.java), [`CapabilityProviderStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityProviderStateAccessor.java), [`LivingEntityCapabilityHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/LivingEntityCapabilityHandlesMixin.java)

**Mowzie's Mobs capabilities kept on the entity.** Mowzie's Mobs asks every living entity for its frozen, living and ability capabilities three times per tick, and the client again per rendered entity, each time walking the entity's capability providers twice. The first answer is now kept on the entity with the provider set it came from, and handed out while the entity's capabilities are valid, the provider set is the same object and the answer has not been invalidated. That is the very object the walk returns. Anything else asks the entity as before.

**Measured:** 187 -> 14 ns per lookup with 25 capability providers, 18 -> 11 ns with Mowzie's providers first, on real classes; 198,003 checks identical.


---

### citadel_model_vertices

**Since:** 1.0.28 · **Target:** Citadel 2.6.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CitadelBoxVerticesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/citadel/CitadelBoxVerticesMixin.java)

**Citadel model boxes without new vectors per vertex.** Citadel draws its model boxes (Alex's Mobs, Alex's Caves, Ice and Fire and many more) with a new vector for every quad's normal and every vertex's position. In a full pack the JIT does not remove them: the review-8 profile had 90 MB of these vectors in 90 seconds, 1.2% of the render thread's time. On the render thread both now come from one reused vector set to the same values, and the same matrix math runs on it, so every vertex written is the one Citadel writes. Other threads allocate as before.

**Measured:** 11,744 -> 800 B per 12-box model render on real classes (5% less time in the bench); 7,480 checks of models compared byte for byte.


---

### lionfishapi_model_vertices

**Since:** 1.0.28 · **Target:** LionfishAPI 3.0 (L_Ender's Cataclysm) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LionfishBoxVerticesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/citadel/LionfishBoxVerticesMixin.java)

**LionfishAPI model boxes without new vectors per vertex.** LionfishAPI carries the same model-box loop as Citadel; the same two vectors now come from one reused vector on the render thread, as in citadel_model_vertices above.

**Measured:** as citadel_model_vertices (the same proof covers both libraries).


---

### alexsmobs_partner_min_scan

**Since:** 1.0.30 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH (acts where mob AI runs) · **Kind:** opt

**Mixin:** [`PartnerSortMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_search/PartnerSortMixin.java)

**Alex's Mobs finds the nearest partner without sorting.** Devil's Hole pupfish looking for a chase partner, fed triops looking for a mate and catfish looking for food sort every candidate nearby by distance and then take only the first. The switch finds that same first candidate in one pass: the nearest one, and among equally near ones the same one as before.

**Idea:** Alex's Mobs: Tweaks, idea text only

**Measured:** a search among 30 candidates 1,325 -> 304 ns, among 300 16.2 -> 2.6 us; 30,000 searches identical (choice, partner links, random draws). Public value for big fish and triops farms; not visible in this pack


---

### slashblade_motion_update_memo

**Since:** 1.0.30 · **Target:** SlashBlade: Resharped 1.9.65 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`MmdMotionPlayerMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/slashblade_motion/MmdMotionPlayerMemoMixin.java), [`MmdPmdModelStampMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/slashblade_motion/MmdPmdModelStampMixin.java)

**SlashBlade player animations stop recomputing the same pose up to 20 times per frame.** SlashBlade animates sword attacks through PlayerAnimator with an MMD model of the player (12,824 vertices). PlayerAnimator asks for the pose of every body part and transform separately, about 20 times per frame per animated player, and each request recomputes the whole model for the same moment: bones, keyframes, IK and every vertex. A request that would repeat the last update of the same model with the same motion and time now keeps that result. The update writes only absolute values, so a repeat writes the same bits again; a motion with face morphs (they blend cumulatively), the look-at mode and any listener on the model's event bus always run the original, and every update clears the model's record, so a model shared by two players never answers for the other. Not in our pack: public value.

**Idea:** VMD Animation Cache (SlashBlade animation cache), idea text only

**Measured:** public value; not visible in this pack. Offline on the real classes (untransformed classes as the baseline, 11 interleaved rounds, median): an animated player's frame 1.52 -> 0.076 ms (76.2 -> 3.8 us per pose request, 20x), idle blade wielders sharing one time 17.6x per update; single updates and all-different times unchanged (1.01x, 1.03x); 40 random scenarios (39,283 updates incl. shared models, subclasses, listeners, look-at, face morphs, exceptions) left every bone, matrix and vertex bit-identical to the original.


---

### alexsmobs_crow_scan_palette_check

**Since:** 1.0.30 · **Target:** Alex's Mobs 1.22.9 · **Side:** BOTH (the goal runs on the server) · **Kind:** opt

**Mixins:** [`CrowAvoidPumpkinsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_c2/CrowAvoidPumpkinsMixin.java), [`ServerChunkCacheHolderAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexsmobs_c2/ServerChunkCacheHolderAccess.java)

**Alex's Mobs: crows' pumpkin search is answered from the chunk's block lists where nothing can be found.** Every few seconds each wild crow looks for something it fears (pumpkins and the like) in a 39 x 11 x 39 box around it: 16,731 block reads, usually to find nothing. A 16x16x16 section of a chunk can only hold the blocks on its block list, so when no list in the box shows a feared block (and every chunk there is already fully loaded), the answer is known: nothing. The search then makes only the chunk lookups the reads would have made, in the same order, so chunk loading and bookkeeping stay exactly as before, and skips the block reads. Anywhere a feared block could be, Alex's Mobs' own search runs. The crows' crop search is left alone (it uses vanilla's search, which another switch covers).

**Measured:** offline on Alex's Mobs' own class, 20,000 searches (loaded and unloaded chunks, pumpkins near and far, old block-list entries, datapack tags) gave the same results, destinations and chunk bookkeeping; a search over open ground took half the time offline, where the chunk lookups dominate; in game the reads it skips cost more.


---

### bomd_block_cache_presence

**Since:** 1.0.30 · **Target:** Bosses of Mass Destruction 1.1.2 · **Side:** BOTH (the scans run on the server) · **Kind:** opt

**Mixins:** [`ChunkBlockCacheCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/ChunkBlockCacheCountMixin.java), [`MobWardSpawnGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/MobWardSpawnGateMixin.java), [`MonolithExplosionGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/MonolithExplosionGateMixin.java), [`LevitationFlightGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/LevitationFlightGateMixin.java)

**Bosses of Mass Destruction: ward, monolith and levitation scans skipped while no such block exists.** BOMD keeps a list of its mob wards, monoliths and levitation blocks per world, and searches it all the time: 81 chunks around every spot where a mob is about to spawn (for a mob ward), 81 chunks around every explosion (for a monolith), and the chunks around every player on every tick (for a levitation block). Each search built a pile of small objects even when the world has none of these blocks, which is the usual case. The list now also keeps a count per block type, updated in the only two places the list changes. While the count is zero the search can find nothing, so it is skipped; as soon as one such block exists BOMD's own search runs as before. Same spawns, same explosion power, same flight. A player who logs out while flying in a levitation beam keeps flight on relog, as before.

**Measured:** offline on BOMD's own classes, 360,000 checks: the counts always matched the list, and spawn checks, explosion power and flight (abilities, packets) were identical over 20,000 random worlds with and without these blocks; with none placed, spawn check 728 -> 13 ns, explosion 712 -> 24 ns, player tick 373 -> 15 ns.


---

### crittersandcompanions_red_panda_gate

**Since:** 1.0.30 · **Target:** Critters and Companions 2.3.5 (Minecraft 1.20.1) · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixin:** [`AvoidEntityGoalRedPandaMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/AvoidEntityGoalRedPandaMixin.java)

**Critters and Companions: mobs that avoid red pandas skip the search while their level has none.** Critters and Companions makes bees, endermen, iron golems, llamas, polar bears, spiders, vexes and wolves avoid tame, alert red pandas. Every other tick each of these mobs searched a 33 x 7 x 33 area for a red panda. While the mob's level holds no red panda at all, that search can only come back empty, so the goal now answers the way it does after an empty search (nothing to avoid, goal not started) without searching. With a red panda anywhere in the level it runs as before. Requires vanilla_entity_class_count_layer; with that switch off this one changes nothing. -Dbons_and_furious.crittersAndCompanionsRedPandaGate.shadow=true runs the original next to the gate and logs any difference (for testing).

**Measured:** offline on Minecraft's own goal and entity search, 2,000 calls with and without the gate gave the same answers; 709 -> 33 ns and 501 -> 0 bytes per call.


---

### fdbosses_spawner_presence_gate

**Since:** 1.0.30 · **Target:** FD Bosses 3.1.0.3 (Minecraft 1.20.1) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BossEventsSpawnerGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fdbosses_c2/BossEventsSpawnerGateMixin.java), [`KineticFieldGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fdbosses_c2/KineticFieldGateMixin.java), [`HellscapeSkyGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fdbosses_c2/HellscapeSkyGateMixin.java)

**FD Bosses: arena-protection, drop, sky and kinetic-field searches are skipped while the level has none to find.** FD Bosses searches for its boss spawners within 100 blocks of every broken or placed block and every explosion (that is how it protects boss arenas), within 50 blocks of a player whose items drop, and every client tick at night within 30 blocks for a Malkuth spawner; on every move of a player or thrown ender pearl it looks for Chesed kinetic fields within 20 blocks. Mining with drills, quarries or area tools runs the 100-block search for every block. While the level holds no entity of the searched kind, the search can only come back empty, so it is now answered with an empty list and FD Bosses' own code runs as before on it. With a spawner or kinetic field anywhere in the level the search runs as before. Requires vanilla_entity_class_count_layer; with that switch off this one changes nothing. -Dbons_and_furious.fdbossesSpawnerPresenceGate.shadow=true runs the original next to the gate and logs any difference (for testing).

**Measured:** offline on FD Bosses' own listeners and Minecraft's entity search, 3,500 calls with and without the gate gave the same results (cancelled events, protected blocks, sky fade, collision shapes). Per broken block 4,361 -> 59 ns and 1,875 -> 88 bytes; per player move 1,168 -> 50 ns; per night-time client tick 1,682 -> 38 ns.


---

### fdbosses_phase_sphere_local_only

**Since:** 1.0.30 · **Target:** FD Bosses 3.1.0.3 (Minecraft 1.20.1) · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`PhaseSphereLocalOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fdbosses_c2/PhaseSphereLocalOnlyMixin.java)

**FD Bosses: the Phase Sphere's client-side effect applies to your own player only.** FD Bosses runs its Phase Sphere code for every player your client sees, but the client part of it is about your own player. While you used the Phase Sphere in multiplayer, every other player in view was given flying, no-clip and not-on-ground on your client (they could look like they float or pass through blocks), and your use timer ran once per player in view each tick instead of once. Now the client part runs only for your own player. Your player and everything the server does are unchanged.

**Measured:** offline on FD Bosses' own handler, 600 calls for your player, other players and server players: other players were changed in 80 of them before (the bug) and never now; your player and server players unchanged.


---

### lionfishapi_fluid_walk_scan

**Since:** 1.0.30 · **Target:** Lionfish API 2.8 (3.0 has the same check) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`LionfishFluidWalkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fluidwalk_c2/LionfishFluidWalkMixin.java)

**Lionfish API: the fluid-walk check reads its cells without throwaway arrays.** Lionfish API (it comes with L_Ender's Cataclysm) checks, for every mob that moves without rising, whether it stands on a fluid it can walk over. Each check built 13 small arrays and 12 block positions, about 0.8 KB of garbage, and read 12 cells although only 6 are different. The check now reads the 6 cells once each, in the same order, with no garbage. A cell is skipped only where reading it again could not change anything (its chunk was read just before and nothing else ran in between); on a chunk's edge, or if the mob changes block during the check, it reads all 12 as before. Same fluid, same height, the same stand-on-fluid event, same result.

**Measured:** offline on the transformed Entity, 1.5 million checks with identical results, events, mob state and chunk bookkeeping; dry ground 832 -> 0 bytes and about half the time per check (161-199 -> 79-122 ns over two runs), standing in water 11.3 -> 6.1 us. Before, the check was 0.45-0.6% of the server thread and 0.8% of its allocation in our pack.


---

### legendary_monsters_camera_null_guard

**Since:** 1.0.30 · **Target:** Legendary Monsters 2.2.2 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`CameraSetupNullGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendarymonsters_c2/CameraSetupNullGuardMixin.java)

**Legendary Monsters: the camera-shake listener no longer throws when there is no local player.** Legendary Monsters' camera listener read the local player's age one line before checking that there is a player, so a camera event without one (possible when another mod renders a world with its own camera) threw an error out of the camera setup. Without a player the listener now does nothing, which is what the rest of it already did in that case; with a player it runs unchanged.

**Measured:** offline on Legendary Monsters' own class: without a player the original throws and the fixed listener returns; with a player both run the same code; switching it off brings the original error back.


---

### mutantmonsters_empty_shoulder_skip

**Since:** 1.0.30 · **Target:** Mutant Monsters 8.0.7 · **Side:** BOTH (every player tick, on the server and on each client) · **Kind:** opt

**Mixin:** [`PlayerEventsHandlerShoulderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mutantmonsters_c2/PlayerEventsHandlerShoulderMixin.java)

**Mutant Monsters: the creeper-minion shoulder check skips empty shoulders.** On every player tick Mutant Monsters looks at both shoulders for its creeper minion, which hisses now and then. It turned the shoulder's entity name into an id and looked it up in the entity list even when the shoulder was empty (no name at all), which can only find nothing. Empty shoulders now skip that lookup. A shoulder with anything named on it (a parrot, a minion, anything else) still goes through Mutant Monsters' own check, unchanged.

**Measured:** offline on Mutant Monsters' own class, 200,000 player ticks with every kind of shoulder (empty, parrots, minions, silenced, broken names, client and server) gave the same sounds, random numbers and errors; a player tick with two empty shoulders 49.4 -> 8.3 ns and 48 -> 0 bytes.


---

### ribbits_performer_absent_guard

**Since:** 1.0.30 · **Target:** Ribbits 3.0.2 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`PerformerAbsentGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ribbits_c2/PerformerAbsentGuardMixin.java)

**Ribbits: removing a maraca player that is not in the audience list no longer throws.** Ribbits removes a maraca performer by walking that performer's audience list without checking that there is one, so removing a performer it no longer tracks threw an error on the server thread. A missing list is now treated as an empty audience; for a tracked performer everything happens as before, in the same order. The situation is not known to occur with Forge 1.20.1's item handling, so this is a guard.

**Measured:** offline on Ribbits' own class: an untracked performer makes the original throw and the fixed method return; performers with an empty or a three-player audience give the same calls and the same result in both.
