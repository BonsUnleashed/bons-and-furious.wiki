# Legendary Spellbooks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Legendary Spellbooks 0.4.1** (mod id `legendary_spellbooks`): your game skips its search for creatures using Flameborn Drift while no player within reach spin attacks and no spell casting mob is in the world, and the trail stays the same. One is a gameplay fix that ships switched off: the Flameborn Drift trail code runs for your own player only, so a drifting player's trail is drawn once instead of once for every player your game ticks. Two are trade-offs that ship switched off: the per-creature tornado search skips its entity walk while a world holds no tornado (but every creature's tick is up to a tenth slower while one exists), and the Annihilation bonus is recomputed only after the spell powers or config factors it reads have changed (a creature whose spell power changes all the time is slower). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`legendary_spellbooks_annihilation_bonus_memo`](#legendary_spellbooks_annihilation_bonus_memo) | Legendary Spellbooks 0.4.1 | SERVER | 1.0.49 | change |
| [`legendary_spellbooks_drift_local_player_only`](#legendary_spellbooks_drift_local_player_only) | Legendary Spellbooks 0.4.1 | CLIENT | 1.0.49 | change |
| [`legendary_spellbooks_drift_scan_gate`](#legendary_spellbooks_drift_scan_gate) | Legendary Spellbooks 0.4.1 | CLIENT | 1.0.49 | opt |
| [`legendary_spellbooks_tornado_presence_gate`](#legendary_spellbooks_tornado_presence_gate) | Legendary Spellbooks 0.4.1 (with Legendary Monsters' tornadoes) | SERVER | 1.0.49 | change |

---

### legendary_spellbooks_tornado_presence_gate

**Since:** 1.0.49 · **Target:** Legendary Spellbooks 0.4.1 (with Legendary Monsters' tornadoes) · **Side:** SERVER · **Kind:** change

**Mixin:** [`LsTornadoScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendaryspellbooks_coo49/LsTornadoScanMixin.java)

**Legendary Spellbooks: no tornado search while no tornado exists.** Legendary Spellbooks lets tornadoes carry creatures: on every tick of every living creature it searches the entities around it for a tornado. With this on, while a world holds no tornado at all (Bons and Furious keeps a count of the tornadoes in each world), that search skips its walk over the entities; with a tornado anywhere in that world it runs exactly as shipped, so creatures are lifted and dropped as before.

**Trade-off** (off by default): with no tornado a creature's tick spends a fifth of the shipped time on this search, but while any tornado exists in the world every creature's tick is up to a tenth slower than shipped. None of Legendary Spellbooks' code is copied.

**Idea:** Collections Of Optimizations (legendaryspellbooks.leanTornadoScan), idea text only

With Collections Of Optimizations: COO's legendaryspellbooks.leanTornadoScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Legendary Spellbooks 0.4.1 (Ryzen 9 3900X): 300 random worlds, 37,176 creature ticks with tornadoes added, removed and moved gave the same tags and falls; per creature tick against the shipped class with no tornado 252 -> 47 ns, with a tornado far away 196 to 213 -> 214 to 223 ns (0.90 to 1.00)

**Ships switched off.** Set the key to `true` to use it.

---

### legendary_spellbooks_drift_scan_gate

**Since:** 1.0.49 · **Target:** Legendary Spellbooks 0.4.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LsDriftScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendaryspellbooks_coo49/LsDriftScanMixin.java)

**Legendary Spellbooks: no Flameborn Drift search while nobody near spin attacks.** For every player your game ticks, Legendary Spellbooks searches all creatures within 64 blocks for one using Flameborn Drift, to draw its trail. Only players and Iron's spell casting mobs can use it, and only while spin attacking. While no player within reach spin attacks, no spell casting mob is in the world and every player in it is one your game tracks (Bons and Furious keeps a count of each kind), the search could find nothing and is skipped; otherwise it runs exactly as shipped, so the trail stays the same. None of Legendary Spellbooks' code is copied.

**Idea:** Collections Of Optimizations (legendaryspellbooks.spinningOnlyDriftScan), idea text only

With Collections Of Optimizations: COO's legendaryspellbooks.spinningOnlyDriftScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Legendary Spellbooks 0.4.1 (Ryzen 9 3900X): 300 random worlds, 10,848 player ticks with players and spell casting mobs spinning near and far gave the same trails, bit for bit; per tick with 500 mobs and nobody spinning 6,560 -> 56 ns against the shipped class; with a player spinning nearby or a spell casting mob in the world the same as shipped (0.99 to 1.00)

---

### legendary_spellbooks_drift_local_player_only

**Since:** 1.0.49 · **Target:** Legendary Spellbooks 0.4.1 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`LsDriftLocalOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendaryspellbooks_coo49/LsDriftLocalOnlyMixin.java)

**Legendary Spellbooks: the Flameborn Drift trail is drawn once, around you.**

**Gameplay fix** (off by default): Legendary Spellbooks runs its Flameborn Drift trail code for every player your game ticks, not only for you, so with other players around every tick searches once per nearby player and a drifting player's trail is drawn once for each of them, several times as dense as meant. With this on it runs for your own player only: one search per tick around you, and each drifting player's trail is drawn once. A drift more than 64 blocks from you is no longer drawn (your game does not show particles that far away anyway). None of Legendary Spellbooks' code is copied.

**Idea:** Collections Of Optimizations (legendaryspellbooks.localPlayerDriftScan), idea text only

With Collections Of Optimizations: COO's legendaryspellbooks.localPlayerDriftScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 200 worlds with 1 to 5 other players near a drifting player, 793 player ticks: off, one search and one trail per ticked player; on, your own search only, with the same trail as before

**Ships switched off.** Set the key to `true` to use it.

---

### legendary_spellbooks_annihilation_bonus_memo

**Since:** 1.0.49 · **Target:** Legendary Spellbooks 0.4.1 · **Side:** SERVER · **Kind:** change

**Mixins:** [`LsAnnihilationMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendaryspellbooks_coo49/LsAnnihilationMemoMixin.java), [`LsAttributeVersionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendaryspellbooks_coo49/LsAttributeVersionMixin.java), [`LsLivingMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendaryspellbooks_coo49/LsLivingMemoMixin.java)

**Legendary Spellbooks: the Annihilation bonus is recomputed only when it can change.** Every second tick of every living creature Legendary Spellbooks looks up its fire, ender and annihilation spell power and recomputes its Annihilation bonus from the first two. With this on, Bons and Furious remembers what the last run read and skips a run in which none of it has changed (the three spell powers untouched, the same config factors), since that run would set the same bonus; after any change the bonus is recomputed exactly as shipped, on the same tick.

**Trade-off** (off by default): a skipped run costs a quarter of a shipped one, but a run right after a change costs up to two fifths more, so a creature whose spell power changes all the time is slower with this on. None of Legendary Spellbooks' code is copied.

**Idea:** Collections Of Optimizations (legendaryspellbooks.annihilationBonusInterval), idea text only

With Collections Of Optimizations: COO's legendaryspellbooks.annihilationBonusInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Ryzen 9 3900X): 400 twin creatures, 9,600 ticks with random changes kept the same attributes and saved data; per creature tick against the shipped class 50.0 -> 12.6 ns with nothing changing, 166 to 170 -> 198 to 234 ns with the fire power changing before every tick

**Ships switched off.** Set the key to `true` to use it.
