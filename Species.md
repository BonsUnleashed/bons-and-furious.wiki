# Species

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Species 3.5** (mod id `species`). One is a client-side fix: a mob disguised with a Wicked Mask no longer crashes the game when another mod draws it ridden or carried. Alex's Caves, Alex's Mobs, Cataclysm, Legendary Monsters, Primal and Unusual Prehistory draw mobs that way. Since 1.0.49 two trade-offs ship switched off: limpets look for nearby players only every few ticks, so they notice a player a few ticks later, and a wicked that is still looking for its haunted mob searches only every few ticks, so it finds it a little later. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`species_limpet_scare_scan_interval`](#species_limpet_scare_scan_interval) | Species 3.5 | SERVER | 1.0.49 | change |
| [`species_post_disguise_guard`](#species_post_disguise_guard) | Species 3.5 | CLIENT | 1.0.45 | fix |
| [`species_wicked_haunt_scan_interval`](#species_wicked_haunt_scan_interval) | Species 3.5 | BOTH | 1.0.49 | change |

---

### species_post_disguise_guard

**Since:** 1.0.45 · **Target:** Species 3.5 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`ForgeClientEventsPostGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/species_post_guard/ForgeClientEventsPostGuardMixin.java)

**no crash when a disguised Species mob is ridden or carried.** Species draws the disguise of anything wearing a Wicked Mask with a stored mob by cancelling its render event. Its listener hears both halves of that event, and the second half cannot be cancelled: normally that half never reaches the disguise code, but Alex's Caves, Alex's Mobs, Cataclysm, Legendary Monsters, Primal and Unusual Prehistory send it themselves when they draw a ridden or held mob, and the game then crashed ("Rendering entity in world"). The disguise code now runs only for the first half; everything else is unchanged.

**Idea:** Collections Of Optimizations (species.fixDoubleRenderListener), idea text only; this narrower variant is ours

With Collections Of Optimizations (tested 5.1, client): its option species.fixDoubleRenderListener fixes the same render listener. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** on the real class over 144 event combinations: the 4 crash combinations throw before and behave like an unmasked mob after, the other 140 are identical; 3.0 ns per call either way (Core Ultra 9 285K).

---

### species_limpet_scare_scan_interval

**Since:** 1.0.49 · **Target:** Species 3.5 · **Side:** SERVER · **Kind:** change

**Mixin:** [`LimpetScareScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/species_c49/LimpetScareScanMixin.java)

**Species limpets look for players every few ticks.** A limpet that is not already fleeing asks the world for every player within four blocks of it each tick, only to set its fright timer back to five seconds. With the switch on it asks only every few ticks (the value) and skips the question on the ticks between.

**Trade-off** (off by default): a limpet notices a player up to the value minus one ticks later, and once the player has gone it calms down up to that many ticks sooner.

**Value:** ticks between a limpet's looks, default 10 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (species.limpetScareScanInterval), idea text only

With Collections Of Optimizations: COO's species.limpetScareScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Species 3.5 (Ryzen 9 3900X): over 100,000 limpet ticks the question ran on exactly every 10th (and with 3, every 3rd) tick of each limpet, with its own arguments; per tick on average 278 -> 41 ns, 416 -> 78 bytes with four players near.

**Ships switched off.** Set the key to `true` to use it.

---

### species_wicked_haunt_scan_interval

**Since:** 1.0.49 · **Target:** Species 3.5 · **Side:** BOTH · **Kind:** change

**Mixin:** [`WickedHauntScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/species_c49/WickedHauntScanMixin.java)

**Species wickeds look for their haunted mob every few ticks.** A wicked that has the id of the mob it haunts but has not found the mob yet (after a load, or for good once that mob is gone) asks the world for every mob within twenty blocks each tick to find it again. With the switch on it asks only every few ticks (the value) and skips the question on the ticks between.

**Trade-off** (off by default): a wicked finds its haunted mob again up to the value minus one ticks later.

**Value:** ticks between a wicked's searches, default 20 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (species.wickedHauntScanInterval), idea text only

With Collections Of Optimizations: COO's species.wickedHauntScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Species 3.5 (Ryzen 9 3900X): over 100,000 wicked ticks the search ran on exactly every 20th (and with 5, every 5th) tick of each wicked; per tick on average 2,442 -> 184 ns, 1,432 -> 110 bytes with 150 mobs near and the haunted mob gone.

**Ships switched off.** Set the key to `true` to use it.
