# RevelationFix

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **RevelationFix 4.8** (mod id `revelationfix`): while no other mod listens for the same events, mobs' revenge-target checks build their event only where RevelationFix's own listener can act on it (the last step, for spiders), and the walk-on-fluid lookup for its Apocalyptium boots runs for players only; each line of text is also checked for RevelationFix's two special colours before a colour map of the line is built. All three are trade-offs that ship switched off: where a check cannot be skipped (another listener is there, a player moves, or a line uses one of the two colours late in it) it costs a little more than without the switch. RevelationFix comes bundled inside Goety Revelation 2.3.5. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`revelationfix_fluid_walk_scan`](#revelationfix_fluid_walk_scan) | RevelationFix 4.8 (in Goety Revelation 2.3.5; 4.7 in 2.3.4fix2 checked equal) | BOTH | 1.0.49 | change |
| [`revelationfix_hurt_by_target_event_skip`](#revelationfix_hurt_by_target_event_skip) | RevelationFix 4.8 (in Goety Revelation 2.3.5; 4.7 in 2.3.4fix2 checked equal) | BOTH | 1.0.49 | change |
| [`revelationfix_outline_precheck`](#revelationfix_outline_precheck) | RevelationFix 4.8 + EndingLib 2.2.2 (in Goety Revelation 2.3.5; 4.7 equal) | CLIENT | 1.0.49 | change |

---

### revelationfix_hurt_by_target_event_skip

**Since:** 1.0.49 · **Target:** RevelationFix 4.8 (in Goety Revelation 2.3.5; 4.7 in 2.3.4fix2 checked equal) · **Side:** BOTH · **Kind:** change

**Mixin:** [`RfHurtByTargetEventSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/revelationfix_coo49/RfHurtByTargetEventSkipMixin.java)

**RevelationFix's revenge-target events only built when a listener can react.** RevelationFix, bundled inside Goety Revelation, builds a new event up to three times in every mob's revenge-target check (every mob with that goal checks every other tick) and posts it on Forge's event bus. Its only listener acts in the last step and only for spiders, so nearly every one of these events comes back unchanged. With the switch on the event is not built while the bus holds no listener for it but RevelationFix's own, unless it is the last step for a spider; while any other listener from any mod is there, every event is posted as before.

**Trade-off** (off by default): while such another listener is there, each of these checks costs a few nanoseconds more than without the switch.

**Idea:** Collections Of Optimizations (revelationfix.skipNonSpiderHurtByTargetEvents), idea text only

With Collections Of Optimizations: COO's revelationfix.skipNonSpiderHurtByTargetEvents makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on RevelationFix's own handlers in the goal, with Forge's event bus and RevelationFix's listener registered: 2,400 random revenge checks (spiders and other mobs; no attacker, mobs, a player, the Spider Darkmage armour) in five listener setups gave the same answer and the same goal and mob values with the switch on and off (12,100 checks, 0 failures), and the spider armour still stops the spider; against RevelationFix's shipped classes in the same JVM (four separately loaded copies of each, three runs, the event traffic of a running pack), with only RevelationFix's listener a mob that was not hurt checks in 25.0 -> 7.4 ns, a mob just hurt in 95.9 -> 44.3 ns, a spider just hurt in 98.6 -> 68.0 ns; with another listener there 31.1 -> 34.2 ns and 115.2 -> 131.0 ns (Ryzen 9 3900X, medians of 15 interleaved rounds).

**Ships switched off.** Set the key to `true` to use it.

---

### revelationfix_outline_precheck

**Since:** 1.0.49 · **Target:** RevelationFix 4.8 + EndingLib 2.2.2 (in Goety Revelation 2.3.5; 4.7 equal) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`RfOutlineScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/revelationfix_coo49/RfOutlineScanMixin.java)

**RevelationFix's text outline check without a colour map for plain text.** For every line of text the game draws, RevelationFix, bundled inside Goety Revelation, builds a map of the colour of every coloured character only to find out whether one of its two special colours is used. With the switch on one pass over the line looks for those two colours first; the map is only built when one of them is there, and text is drawn exactly as before.

**Trade-off** (off by default): a line that does carry one of the two colours late in the line is checked more slowly than without the switch.

**Idea:** Collections Of Optimizations (revelationfix.skipOutlineScan), idea text only

With Collections Of Optimizations: COO's revelationfix.skipOutlineScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on RevelationFix's own font hook with EndingLib's colour codes: 3,000 random lines (game colours, RGB colours, RevelationFix's two colours, joined and reversed lines) gave the same answer and were drawn the same way end to end (12,011 checks, 0 failures); against EndingLib's own colour map code in the same JVM (four separately loaded copies of each, three runs), a 41-character tooltip line without the two colours 187 -> 133 ns and 983 -> 32 bytes, a line all in one of them 220 -> 211 ns, a line with one of them in its last word 195 -> 248 ns (Ryzen 9 3900X, medians of 15 interleaved rounds).

**Ships switched off.** Set the key to `true` to use it.

---

### revelationfix_fluid_walk_scan

**Since:** 1.0.49 · **Target:** RevelationFix 4.8 (in Goety Revelation 2.3.5; 4.7 in 2.3.4fix2 checked equal) · **Side:** BOTH · **Kind:** change

**Mixin:** [`RfFluidStandScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/revelationfix_fluid_coo49/RfFluidStandScanMixin.java)

**RevelationFix's walk-on-fluid lookup only for entities a listener can lift.** RevelationFix, bundled inside Goety Revelation, looks up the fluid in six blocks around every mob, animal and player on every move that is not upward, so that a player in its Apocalyptium boots can walk on water and lava. With the switch on the lookup is skipped for every entity that is not a player while the bus holds no listener for that event but RevelationFix's own; players, and every entity while any other listener from any mod is there, keep the lookup as before.

**Trade-off** (off by default): a player's move, and every move while such another listener is there, costs a few nanoseconds more than without the switch.

**Idea:** Collections Of Optimizations (revelationfix.skipMobFluidStandScan), idea text only

With Collections Of Optimizations: COO's revelationfix.skipMobFluidStandScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on RevelationFix's own handler in the entity move, with Forge's event bus and RevelationFix's listener registered: 1,800 random moves (zombies, cows, spiders, armour stands, players with and without the boots, sneaking or not, items; water and lava, still and flowing; up, level and down) in six listener setups gave the same movement, fall distance and ground state with the switch on and off (20,001 checks, 0 failures), and the booted player still stands on the fluid; against RevelationFix's shipped handler in the same JVM (four separately loaded copies of each, three runs, the event traffic of a running pack), a mob on dry ground moves in 115 -> 6.9 ns and 544 -> 0 bytes, a falling mob in 124 -> 16.4 ns, a mob wading in water in 4,450 -> 7.1 ns and 9,728 -> 0 bytes; a player on dry ground 116 -> 121 ns, a mob on dry ground while another listener is there 115 -> 121 ns (Ryzen 9 3900X, medians of 15 interleaved rounds).

**Ships switched off.** Set the key to `true` to use it.
