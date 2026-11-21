# Terramity

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Terramity 0.9.8-forge-1.20.1** (mod id `terramity`): its animation dispatcher returns early for entities that are not its own, and since 1.0.45 its look and aura accessories skip their scans on the client. Since 1.0.45 its held-item animation handler is covered on [[MCreator mods]]. Since 1.0.49 a trade-off that ships switched off lets its items and beams reuse a ray they have just traced instead of tracing it again, so a repeated ray cannot see a block that changed in between. A gameplay fix that ships switched off makes its Phasing, Flipped Gravity, Dizzy and Conductite Scouter screen effects follow only your own player, and stops Terramity from switching off screen effects it did not put on. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`terramity_animation_entity_guard`](#terramity_animation_entity_guard) | Terramity 0.9.8 | BOTH | 1.0.12 | opt | skips 45 type checks |
| [`terramity_client_scan_skip`](#terramity_client_scan_skip) | Terramity 0.9.8 | CLIENT | 1.0.45 | opt | client: 192 µs and 114 KB → 0.1 µs per firing tick |
| [`terramity_phasing_shader_local_only`](#terramity_phasing_shader_local_only) | Terramity 0.9.8 | CLIENT | 1.0.49 | change | only your own player sets your screen effect; no timing |
| [`terramity_procedure_clip_reuse`](#terramity_procedure_clip_reuse) | Terramity 0.9.8 | BOTH | 1.0.49 | change | 61.0 → 21.4 µs and 127 → 49 KB per 64-step Conductite Scouter scan |

---

### terramity_animation_entity_guard

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-terramity.js`
**Patched:** `net.mcreator.terramity.init.EntityAnimationFactory.onEntityTick`
**Mixin (since 1.0.20):** [`TerramityAnimationGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator/TerramityAnimationGuardMixin.java)

**What upstream did.** Terramity's generated animation dispatcher tests **45 entity-type branches** on every non-null living-tick event, for every living entity in the world, even though a class-header audit shows all 45 target classes directly implement GeckoLib's `GeoEntity`. An entity that is not a `GeoEntity` cannot match any branch.

**What the patch does.** For the ordinary Forge `LivingTickEvent`, returns after the original null checks when the entity is not a `GeoEntity`. The complete original body runs for every `GeoEntity` and for custom event subclasses whose entity getter could behave differently.

**What stays the same.** All animation reads, writes, resets and tick timing on eligible entities; no animation-result cache and no reduced frequency. Terramity's license does not permit redistributing its method bodies, so this patch carries only its own inserted code and leaves the unchanged body in the installed class behind an exact fingerprint.

**Measured.** terramity-unrelated 57.34 → 55.10 ns (−3.9 %); the saving per unrelated entity is small here because Terramity's chain is cheap per branch, but it runs for every living entity every tick.

---

### terramity_client_scan_skip

**Since:** 1.0.45 · **Target:** Terramity 0.9.8 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`TerramityLookScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_look/TerramityLookScanMixin.java), [`TerramityAuraScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_look/TerramityAuraScanMixin.java)

**Terramity: the look and aura accessories skip their client-side scans.** The Conductite Scouter helmet and the Void Glasses cast 192 rays and run 64 entity searches every 8 to 10 ticks for their wearer, and the Malware and Phantom Amulet search and sort every entity within 15 blocks every tick, on the client as on the server. Their only effects (a health message, Glowing, cooldown effects) happen on the server, so on the client the scans now do not run; the item timer they keep is still written. Nothing changes on the server.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1): its option terramity.skipClientCurioScans skips the same four procedures on the client (whole procedures, timer writes included). While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the transformed classes with a real client level (Core Ultra 9 285K): 3,000 calls on client and server levels (10,413 checks, 0 differences). Client, per firing tick: 192 us and 114 KB before, 0.1 us with the switch (Malware / Phantom Amulet, every tick: 0.7-0.8 us -> 0.06 us).

---

### terramity_procedure_clip_reuse

**Since:** 1.0.49 · **Target:** Terramity 0.9.8 · **Side:** BOTH · **Kind:** change

**Mixins:** [`ConductiteScouterHelmetTickEventClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_c49/ConductiteScouterHelmetTickEventClipMixin.java), [`FinalKamehamehaOnEntityTickUpdateClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_c49/FinalKamehamehaOnEntityTickUpdateClipMixin.java), [`GalickGunOnEntityTickUpdateClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_c49/GalickGunOnEntityTickUpdateClipMixin.java), [`SnifferKamehamehaOnEntityTickUpdateClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_c49/SnifferKamehamehaOnEntityTickUpdateClipMixin.java), [`TGHandOnEntityTickUpdateClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_c49/TGHandOnEntityTickUpdateClipMixin.java), [`VoidGlassesWhileBaubleIsEquippedTickClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_c49/VoidGlassesWhileBaubleIsEquippedTickClipMixin.java)

**Terramity reuses a ray it has just traced.** Several Terramity items and beams trace the same ray through the world two or three times in a row every tick, once for each coordinate of the block it hits: the Conductite Scouter and the Void Glasses do it for 64 steps along your view, the TG hand and the Kamehameha and Galick Gun beams two or three times a tick. With the switch on, a ray that repeats the one just traced, from the same start to the same end in the same world, gets that ray's result instead of being traced again; every other ray is traced as before.

**Trade-off** (off by default): a repeated ray cannot see a block that changed while the first one was being traced (a server waiting for a chunk to load does other chunk work in between).

**Idea:** Collections Of Optimizations (terramity.memoizeProcedureRaycasts), idea text only

With Collections Of Optimizations: COO's terramity.memoizeProcedureRaycasts makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Terramity 0.9.8 (Core Ultra 9 285K): 25,600 Conductite Scouter scan steps gave the same hit for every ray with the switch on and off (41,258 of 76,800 traces left out); one scan of 64 steps 61.0 -> 21.4 microseconds, 127 -> 49 kilobytes.

**Ships switched off.** Set the key to `true` to use it.

---

### terramity_phasing_shader_local_only

**Since:** 1.0.49 · **Target:** Terramity 0.9.8 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`TerramityPhasingShaderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terramity_client_c49/TerramityPhasingShaderMixin.java)

**Terramity screen effects follow only your own player.** Terramity's Phasing, Flipped Gravity and Dizzy states and its Conductite Scouter display put a screen effect on the player who has them. Its check runs for every player your game shows, other players included, so another player's Phasing turned your screen inverted, and while a player had none of these states it switched off whatever screen effect was on, every tick: your own Terramity effect, the game's spectator views of a creeper, spider or enderman, or another mod's effect.

**Gameplay fix** (off by default): with the switch on only your own player's states set your screen effect, and Terramity only switches off an effect it put on itself.

**Idea:** Collections Of Optimizations (terramity.fixPhasingShaderStomp), idea text only

With Collections Of Optimizations: COO's terramity.fixPhasingShaderStomp makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Terramity 0.9.8 (Ryzen 9 3900X): 20,000 random ticks of your own player, other players, mobs and server worlds followed that rule every time; 3,615 other players' or mobs' ticks that changed your screen and 586 switch-offs of another mod's or the game's effect no longer happened, everything else stayed Terramity's own.

**Ships switched off.** Set the key to `true` to use it.
