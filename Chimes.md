# Chimes

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Chimes 2.0.1** (mod id `chimes`): wind chimes and wind bells look for hunting phantoms around them on every tick, and while the world holds no phantom that search now skips its walk over the entity sections. Your game also skips it while no phantom on your side has a target, which only the server gives them. One is a trade-off that ships switched off: on the server each chime and bell searches only every few ticks, so a phantom that starts hunting nearby can be calmed up to 3 ticks later at the default. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`chimes_client_phantom_scan_skip`](#chimes_client_phantom_scan_skip) | Chimes 2.0.1 | CLIENT | 1.0.49 | opt |
| [`chimes_phantom_scan_interval`](#chimes_phantom_scan_interval) | Chimes 2.0.1 | SERVER | 1.0.49 | change |
| [`chimes_phantom_scan_presence_gate`](#chimes_phantom_scan_presence_gate) | Chimes 2.0.1 | BOTH | 1.0.49 | opt |

---

### chimes_phantom_scan_presence_gate

**Since:** 1.0.49 · **Target:** Chimes 2.0.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`WindChimePresenceGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/WindChimePresenceGateMixin.java), [`WindBellPresenceGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/WindBellPresenceGateMixin.java)

**Chimes: wind chimes and wind bells stop walking the entity sections while the world holds no phantom.** Every wind chime and wind bell asks the world, every tick and on both sides, for every phantom in a box around it (21 x 51 x 21 blocks for a chime, 9 x 9 x 9 for a bell) and calms the ones that hunt someone. That search walks the 28 to 45 entity sections the box touches. vanilla_entity_class_count_layer now counts phantoms while Chimes is installed; while the world holds none, the search leaves out its walk (see vanilla_entity_walk_skip) and finds nothing, as it would have found nothing. With a phantom anywhere in that world the search runs in full.

**Idea:** Collections Of Optimizations (chimes.skipClientPhantomScan, chimes.phantomScanInterval), idea text only

**Measured:** offline on Chimes' own block entities and the game's own level, 300 mobs around and no phantom: 366 ns and 390 bytes -> 170 ns and 252 bytes per chime or bell tick; 4,000 random worlds on both sides, the same calms, sounds, block entity state and profiler counts as without the switch (Ryzen 9 3900X).

---

### chimes_client_phantom_scan_skip

**Since:** 1.0.49 · **Target:** Chimes 2.0.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`WindChimeClientSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/WindChimeClientSkipMixin.java), [`WindBellClientSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/WindBellClientSkipMixin.java), [`MobClientTargetWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/MobClientTargetWatchMixin.java), [`PhantomClassWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/PhantomClassWatchMixin.java)

**Chimes: your game skips the wind chime and wind bell phantom searches while no phantom on your side can be hunting.** Chimes runs the chime and bell phantom search on your own game too, every tick per chime in view, although only a phantom with a target can be calmed and in your game phantoms never get one (the server decides who they hunt). With the switch on your game leaves that search's walk out while no phantom on your side has a target. It watches for one: the first time any mod gives a phantom in your game a target, or a mod changes how phantoms report their target, your game searches as Chimes does for the rest of the session. The server is not affected.

**Idea:** Collections Of Optimizations (chimes.skipClientPhantomScan), idea text only

With Collections Of Optimizations: COO's chimes.skipClientPhantomScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Chimes' own block entities and the game's own client level, six phantoms in the boxes and 300 mobs around: 500 ns and 568 bytes -> 187 ns and 284 bytes per chime or bell tick; 4,000 random worlds, the same results wherever no phantom on the client had a target (Ryzen 9 3900X).

---

### chimes_phantom_scan_interval

**Since:** 1.0.49 · **Target:** Chimes 2.0.1 · **Side:** SERVER · **Kind:** change

**Mixins:** [`WindChimeScanIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/WindChimeScanIntervalMixin.java), [`WindBellScanIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chimes_coo49/WindBellScanIntervalMixin.java)

**Chimes: wind chimes and wind bells look for phantoms every few ticks.** While phantoms are around, every wind chime and wind bell searches its box for them every tick to calm the ones that hunt someone. With the switch on each chime and bell searches only every few ticks (the value), each on its own tick so that neighbouring chimes take turns, and skips the search on the ticks between.

**Trade-off** (off by default): a phantom that starts hunting near a chime or bell is calmed up to the value minus one ticks later (its hurt sound comes that much later too).

**Value:** ticks between a chime's or bell's searches, default 4 (COO's default), range 1-100

**Idea:** Collections Of Optimizations (chimes.phantomScanInterval), idea text only

With Collections Of Optimizations: COO's chimes.phantomScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Chimes' own block entities, six phantoms and 300 mobs around: 495 ns and 625 bytes -> 297 ns and 526 bytes per chime or bell tick at 4; over 3,000 hunts every calm came on the block's next search tick, at most 3 ticks late at 4 and 1 at 2 (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
