# TACT

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **TACT 1.3.0 (1.5.3 identical) with Alex's Caves 2.0.2** (mod id `tact`): when TACT's `unlockAllCompendiumInfo` option is on (TACT's default is off), the Alex's Caves compendium unlock at each login saves the book and sends it to every online player once instead of after each of its 36 steps; the book that ends up saved and on every client is the same. One is a gameplay fix that ships switched off: the subterranodon flight meter stays between empty and full when TACT's meter speed options are above 1; at the default speeds of 1 nothing changes. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`tact_compendium_unlock_single_save`](#tact_compendium_unlock_single_save) | TACT 1.3.0 (1.5.3 identical) with Alex's Caves 2.0.2 | SERVER | 1.0.49 | opt |
| [`tact_subterranodon_meter_clamp`](#tact_subterranodon_meter_clamp) | TACT 1.3.0 (1.5.3 identical) with Alex's Caves 2.0.2 | BOTH | 1.0.49 | change |

---

### tact_compendium_unlock_single_save

**Since:** 1.0.49 · **Target:** TACT 1.3.0 (1.5.3 identical) with Alex's Caves 2.0.2 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`CompendiumSingleSaveMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tact_coo49/CompendiumSingleSaveMixin.java)

**TACT: the Alex's Caves compendium unlock saves the book once.** With TACT's unlockAllCompendiumInfo on, every login walks the Alex's Caves biomes and unlocks the cave book page by page, and after each of its 36 steps writes the whole book into the player's data and sends it to every player online. Only the last of those writes stays: the book is one object in memory for the whole walk and nothing reads the saved copy in between. The switch holds the writes back and does the last one once when the walk ends (also when it stops with an error): the same book in the player's data and the same final copy on every client. Exact variant: the 35 superseded intermediate writes and broadcasts are not done. With the option off (TACT's default) nothing changes. None of TACT's or Alex's Caves' code is copied.

**Idea:** Collections Of Optimizations (tact.batchCompendiumUnlockSave), idea text only

With Collections Of Optimizations: COO's tact.batchCompendiumUnlockSave makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes: the walk makes one book object, passes it to its one save call, and reads no saved data in between (bytecode check of TACT 1.3.0 and Alex's Caves 2.0.2); 36 saves -> 1 with the same book and player, an error mid-walk still saves once; with the option off no save either way. Per login: 36 writes and 36 broadcasts to every online player -> 1 each.

---

### tact_subterranodon_meter_clamp

**Since:** 1.0.49 · **Target:** TACT 1.3.0 (1.5.3 identical) with Alex's Caves 2.0.2 · **Side:** BOTH · **Kind:** change

**Mixin:** [`SubterranodonMeterClampMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tact_coo49/SubterranodonMeterClampMixin.java)

**TACT: the subterranodon flight meter stays between empty and full.** TACT's subterranodon flight meter speed options scale each change of the meter after Alex's Caves has kept it between empty and full, so a speed above 1 drains the meter below empty (it then has to refill from below zero before the bar moves) or charges it past full. At the default speeds of 1 this cannot happen.

**Gameplay fix** (off by default): the meter TACT stores is held between empty and full (or the value Alex's Caves asked for, should that ever lie outside); at speeds of 1 nothing changes. None of TACT's or Alex's Caves' code is copied.

**Idea:** Collections Of Optimizations (tact.clampSubterranodonMeter), idea text only

**Measured:** offline on the real classes with TACT's own mixin applied: 672 meter updates at speeds 0.5 to 3; switch off = TACT's formula (132 of them store a meter outside 0..1), on = the same value held in range (exactly those 132 change; all 42 updates at speeds of 1 identical).

**Ships switched off.** Set the key to `true` to use it.
