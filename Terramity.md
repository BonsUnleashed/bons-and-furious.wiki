# Terramity

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Terramity 0.9.8-forge-1.20.1** (mod id `terramity`): its animation dispatcher returns early for entities that are not its own, and since 1.0.45 its look and aura accessories skip their scans on the client. Since 1.0.45 its held-item animation handler is covered on [[MCreator mods]]. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`terramity_animation_entity_guard`](#terramity_animation_entity_guard) | Terramity 0.9.8 | BOTH | 1.0.12 | opt | skips 45 type checks |
| [`terramity_client_scan_skip`](#terramity_client_scan_skip) | Terramity 0.9.8 | CLIENT | 1.0.45 | opt | client: 192 µs and 114 KB → 0.1 µs per firing tick |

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
