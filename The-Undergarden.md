# The Undergarden

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **The Undergarden 0.8.14** (mod id `undergarden`): scintlings lay their goo trail on the server only, so a client no longer places goo of its own that the server never placed (with mob griefing off on the server, players met goo that held them like real goo). One is a gameplay fix that ships switched off: angry munchers obey the mob griefing rule for walls too, not only for floors and ceilings. Three are trade-offs that ship switched off: a scintling standing still tries its goo only every few ticks (goo mined from under it grows back a little later), rotspawns look for repellent blocks only while a player is near (with nobody near they no longer run from them), and their repellent searches are spread over two seconds instead of all running on one tick (each reacts up to two seconds earlier or later). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`undergarden_muncher_mob_griefing`](#undergarden_muncher_mob_griefing) | The Undergarden 0.8.14 | SERVER | 1.0.49 | change |
| [`undergarden_rotspawn_repel_player_radius`](#undergarden_rotspawn_repel_player_radius) | The Undergarden 0.8.14 | BOTH | 1.0.49 | change |
| [`undergarden_rotspawn_repel_stagger`](#undergarden_rotspawn_repel_stagger) | The Undergarden 0.8.14 | BOTH | 1.0.49 | change |
| [`undergarden_scintling_goo_server_only`](#undergarden_scintling_goo_server_only) | The Undergarden 0.8.14 | CLIENT | 1.0.49 | fix |
| [`undergarden_scintling_idle_goo_interval`](#undergarden_scintling_idle_goo_interval) | The Undergarden 0.8.14 | SERVER | 1.0.49 | change |

---

### undergarden_scintling_goo_server_only

**Since:** 1.0.49 · **Target:** The Undergarden 0.8.14 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`ScintlingGooServerOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/undergarden_coo49/ScintlingGooServerOnlyMixin.java)

**The Undergarden: scintlings lay their goo trail on the server only.** A scintling asks Forge's mob griefing event and puts goo blocks into the air under it on every tick, with no side check, so every client that sees it places goo of its own: with the client's own game rules (mobGriefing is never sent to clients, so it is always on there) and the client's smoothed position. On a server with mobGriefing off, or where the positions differ, players meet goo blocks the server never placed, which hold them like real goo until the chunk is sent again. The switch answers the mob griefing question with no on a client, without posting the event, so the client places nothing itself. Fix: the client no longer places goo of its own; goo appears when the server's block update arrives, as for every block a mob places (and the client no longer posts the event or reads the blocks under each scintling).

**Idea:** Collections Of Optimizations (undergarden.leanScintlingGooTrail), idea text only

With Collections Of Optimizations: COO's undergarden.leanScintlingGooTrail makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real aiStep (stock class vs the switch): 3,000 random cases; on a client level stock posted the event 1,525 times and wrote goo, 262 times where a server with mobGriefing off writes none; with the switch 0 posts and 0 writes; on a server level identical; client tail 67.9 ns and 96 B -> 11.0 ns and 0 B (Ryzen 9 3900X, medians).

---

### undergarden_scintling_idle_goo_interval

**Since:** 1.0.49 · **Target:** The Undergarden 0.8.14 · **Side:** SERVER · **Kind:** change

**Mixin:** [`ScintlingIdleGooMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/undergarden_coo49/ScintlingIdleGooMixin.java)

**The Undergarden: scintlings standing still try their goo less often.** Every scintling posts Forge's mob griefing event and reads the blocks under it on every tick to lay goo, also when it has not moved and the goo is already there. While a scintling stands exactly where it last tried, the switch lets it try again only every few ticks; any movement, however small, tries at once.

**Trade-off** (off by default): goo mined from under a scintling that stands still grows back up to that many ticks later (half a second at 10), and mods listening to the mob griefing event see fewer of them. A value of 1 is the original.

**Value:** ticks between tries of a scintling that stands still, default 10 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (undergarden.scintlingIdleGooInterval), idea text only

With Collections Of Optimizations: COO's undergarden.scintlingIdleGooInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real aiStep, 60 walks of 600 ticks: every tick identical or the documented wait (never more than 9 in a row; event posts 36,000 -> 6,864; at 2: -> 19,663, never 2 in a row); a standing scintling's tick 60.5 ns and 96 B -> 17.4 ns and 10 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### undergarden_muncher_mob_griefing

**Since:** 1.0.49 · **Target:** The Undergarden 0.8.14 · **Side:** SERVER · **Kind:** change

**Mixin:** [`MuncherGriefingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/undergarden_coo49/MuncherGriefingMixin.java)

**The Undergarden: munchers obey mob griefing for walls too.** An angry muncher eats the blocks it bumps into: through floors and ceilings only when the mob griefing rule allows it, but through walls always, because the mod's check only guards the floor and ceiling case.

**Gameplay fix** (off by default): the rule also guards walls, so with mobGriefing off, or with a claim mod that denies mob griefing, munchers no longer eat through walls; with mobGriefing on nothing changes, except that the wall case now asks the mob griefing event too (still at most once per tick).

**Idea:** Collections Of Optimizations (undergarden.muncherRespectMobGriefing), idea text only

With Collections Of Optimizations: COO's undergarden.muncherRespectMobGriefing makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real aiStep: all 48 cases of aggressive x wall x floor or ceiling x mobGriefing x listener answer (none, deny, allow): the 12 wall cases now ask the event once and eat only when it allows; the other 36 identical to the original (event posts and eating).

**Ships switched off.** Set the key to `true` to use it.

---

### undergarden_rotspawn_repel_player_radius

**Since:** 1.0.49 · **Target:** The Undergarden 0.8.14 · **Side:** BOTH · **Kind:** change

**Mixin:** [`RotspawnRepelRadiusMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/undergarden_coo49/RotspawnRepelRadiusMixin.java)

**The Undergarden: rotspawns look for repellents only near players.** Every 40 ticks each rotling, rotwalker and rotbeast reads the block at all 9,801 positions of a 33 x 9 x 33 box around it, looking for warped fungus, respawn anchors or nether portals to run from, on the server and again on every client that sees it. The switch leaves the search out while no player is within the set distance of the rotspawn.

**Trade-off** (off by default): rotspawns with no player near no longer run from repellent blocks.

**Value:** blocks to the nearest player, default 48 (COO's default), range 1-256

**Idea:** Collections Of Optimizations (undergarden.rotspawnRepelScanRadius), idea text only

With Collections Of Optimizations: COO's undergarden.rotspawnRepelScanRadius makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real aiStep, 400 random cases at 48: with a player within reach the same hit and the same 9,801 block reads, without one no search (159 of 267 would have fled); a search tick without a player near 110,950 ns and 235 KB -> 210 ns and 70 B on a map-backed test level (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### undergarden_rotspawn_repel_stagger

**Since:** 1.0.49 · **Target:** The Undergarden 0.8.14 · **Side:** BOTH · **Kind:** change

**Mixin:** [`RotspawnRepelStaggerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/undergarden_coo49/RotspawnRepelStaggerMixin.java)

**The Undergarden: rotspawn repellent searches spread over two seconds.** The rotspawn repellent search (9,801 block reads) runs when a rotspawn's age is a multiple of 40 ticks, so a group spawned together searches on the same tick, every two seconds: a lag spike. The switch gives each rotspawn a fixed offset from its entity id: the same number of searches per rotspawn, spread over the 40 ticks.

**Trade-off** (off by default): each rotspawn checks for repellents at its own moment, up to 39 ticks earlier or later than before, so it can start running from a repellent up to two seconds earlier or later.

**Idea:** Collections Of Optimizations (undergarden.staggerRotspawnRepelScan), idea text only

With Collections Of Optimizations: COO's undergarden.staggerRotspawnRepelScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real aiStep, a group of 20 spawned on one tick over 400 ticks: 200 searches in both, 10 per rotspawn at its documented offset; searches on one tick 20 -> 1 (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
