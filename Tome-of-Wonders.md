# Tome of Wonders

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Tome of Wonders 1.0.0** (mod id `tome_of_wonders`), both server-side. One is a fix: squills that spawn while new chunks generate no longer put the rest of their school straight into the live world from the generation thread, which could crash the server or damage its entity lists; the server thread adds the same squills at the same positions moments later. The other is a trade-off that ships switched off: natural baitfish schools bring at most 24 extra fish instead of up to 72, about a third of the fish. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`tome_of_wonders_baitfish_school_cap`](#tome_of_wonders_baitfish_school_cap) | Tome of Wonders 1.0.0 | SERVER | 1.0.49 | change |
| [`tome_of_wonders_squill_school_main_thread`](#tome_of_wonders_squill_school_main_thread) | Tome of Wonders 1.0.0 | SERVER | 1.0.49 | fix |

---

### tome_of_wonders_baitfish_school_cap

**Since:** 1.0.49 · **Target:** Tome of Wonders 1.0.0 · **Side:** SERVER · **Kind:** change

**Mixin:** [`BaitfishSchoolCapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tome_of_wonders_coo49/BaitfishSchoolCapMixin.java)

**Tome of Wonders: smaller natural baitfish schools.** When a baitfish spawns naturally or with a new chunk (and the mod's school spawning option is on), it brings up to 72 more baitfish along at once, past the water mob cap, and the game spawns fish in packs, so one spawn attempt can add a few hundred fish that all swim, think and push each other afterwards. With the switch on a school brings at most the value's number of extra fish. How schools swim and gather is not changed.

**Trade-off** (off by default): natural baitfish schools are smaller (about a third of the fish with the default value).

**Value:** extra fish a school brings at most, default 24 (COO's default), range 0-72 (72 = the original)

**Idea:** Collections Of Optimizations (tomeofwonders.baitfishSchoolCap), idea text only

With Collections Of Optimizations: COO's tomeofwonders.baitfishSchoolCap makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tome of Wonders 1.0.0 (Ryzen 9 3900X): 400 natural spawns: 36.33 extra fish per spawn without the switch, 11.77 with it (value 2: 0.52; value 72: the same as without); one spawn with its school 71.5 -> 23.2 us (358 -> 117 KB), and the fish not spawned cost nothing later

**Ships switched off.** Set the key to `true` to use it.

---

### tome_of_wonders_squill_school_main_thread

**Since:** 1.0.49 · **Target:** Tome of Wonders 1.0.0 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`SquillSchoolThreadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tome_of_wonders_coo49/SquillSchoolThreadMixin.java)

**Tome of Wonders squill schools join the world on the server thread.** Squills also spawn while new chunks generate, on a world generation thread, and each one then put up to 19 more squills of its school straight into the live world from that thread while the server thread was using the same entity lists: a crash or a damaged entity list waiting to happen. The school members are now handed to the server thread, which adds the same squills at the same positions moments later. Squills that spawn on the server thread (natural spawns) are not affected.

**Idea:** Collections Of Optimizations (tomeofwonders.safeSquillSchoolWorldgen), idea text only

With Collections Of Optimizations: COO's tomeofwonders.safeSquillSchoolWorldgen makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tome of Wonders 1.0.0 (Ryzen 9 3900X): 300 world generation spawns with 2,934 school members: all 2,934 were added from the generation thread without the fix and none with it, every member at the same position; 300 natural spawns were the same
