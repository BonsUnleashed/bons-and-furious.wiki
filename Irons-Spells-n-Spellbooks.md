# Iron's Spells 'n Spellbooks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Iron's Spells 'n Spellbooks 1.20.1-3.16.3 (and 1.20.1-3.15.6 for one control)** (mod id `irons_spellbooks`), both client-side: the search for players and spell casting mobs within 64 blocks that it runs at the end of each of your ticks, to draw the burning dash trail and the particles of the Ray of Siphoning, Recall and Raise Hell casts, is skipped while no player within reach is casting or spin attacking and no spell casting mob is in the world. One is a fix: the spell state it keeps for other players is cleared when you leave or join a world, so the table no longer grows for the whole session and a player in the next world is no longer shown with an old player's cast or trail. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`irons_spellbooks_caster_scan_gate`](#irons_spellbooks_caster_scan_gate) | Iron's Spells 'n Spellbooks 1.20.1-3.16.3 | CLIENT | 1.0.49 | opt |
| [`irons_spellbooks_synced_data_session_clear`](#irons_spellbooks_synced_data_session_clear) | Iron's Spells 'n Spellbooks 1.20.1-3.15.6 and 1.20.1-3.16.3 | CLIENT | 1.0.49 | fix |

---

### irons_spellbooks_caster_scan_gate

**Since:** 1.0.49 · **Target:** Iron's Spells 'n Spellbooks 1.20.1-3.16.3 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`IronsCasterScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ironsspellbooks_coo49/IronsCasterScanMixin.java)

**Iron's Spells 'n Spellbooks: no spell particle search while nobody near casts.** At the end of each of your ticks Iron's Spells looks for every player and spell casting mob within 64 blocks of you (a search through the entities of a 128-block box) to draw the burning dash trail and the particles of the Ray of Siphoning, Recall and Raise Hell casts. While no player within reach is casting or spin attacking, no spell casting mob is in the world and every player in it is one your game tracks (Bons and Furious keeps a count of each kind), that search could find nothing to draw and is skipped; otherwise it runs exactly as shipped, so every particle stays the same. With Iron's Spells 'n Spellbooks 1.20.1-3.15.6 the switch stands aside quietly. None of Iron's code is copied.

**Idea:** Collections Of Optimizations (vanilla.ironsspellbooksFlatSpellcasterScan), idea text only

With Collections Of Optimizations: COO's vanilla.ironsspellbooksFlatSpellcasterScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Iron's Spells 'n Spellbooks 1.20.1-3.16.3 (Ryzen 9 3900X): 300 random worlds, 3,600 of your ticks with players and spell casting mobs casting, spin attacking and moving near and far gave the same particles, bit for bit; per tick with 500 mobs and 3 players around and nobody casting 4,917 -> 189 ns against the shipped class; with a player casting nearby or a spell casting mob in the world the same as shipped (0.99)

---

### irons_spellbooks_synced_data_session_clear

**Since:** 1.0.49 · **Target:** Iron's Spells 'n Spellbooks 1.20.1-3.15.6 and 1.20.1-3.16.3 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`IronsSyncedDataMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ironsspellbooks_coo49/IronsSyncedDataMixin.java)

**Iron's Spells 'n Spellbooks: other players' spell state is forgotten when you change worlds.** Iron's Spells keeps the spell state it receives for each player (casting, spin attack and the like) in a table that is never emptied, so the table grows for as long as the game runs, and in the next world or server a player who gets an entity number used before is shown with the old player's cast or trail until their own state arrives. Bons and Furious empties the table when you leave a world and when you join one; inside a world nothing changes. None of Iron's code is copied.

**Idea:** Collections Of Optimizations (ironsspellbooks.clearStaleSyncedData), idea text only

With Collections Of Optimizations: COO's ironsspellbooks.clearStaleSyncedData makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: the bug reproduced (a player of the next world with an old entity number was shown casting the old player's Recall), gone with this on; 200 random sequences, 12,000 packets, leaves, joins and lookups: the table always held exactly the current world's players
