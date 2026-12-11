# Simply Swords

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **Simply Swords 1.56.0-1.20.1** (mod id `simplyswords`; 1.70.2 for two of the 1.0.49 controls): a config file whose bytes have not changed is not parsed again. Since 1.0.49 a unique weapon outside the main hand no longer makes Simply Swords read its config file from disk for footfall particles on every tick, and on 1.70.2 the incapacitation check runs without its shared lock and loot unpacking keeps its empty per-thread list instead of building a new one on every container access. A trade-off that ships switched off answers a config value asked again within an interval (1000 milliseconds by default) from the last read, so an edit made while the game runs takes effect up to that much later. Since 1.0.50 its four loot table hooks look at the table name before they read the Loot config file, so the file is read only for the tables a hook can act on, not for every table that loads. Since 1.1.0 each call of such a hook reads the file once, not once for every setting it asks for. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`simplyswords_config_reread_interval`](#simplyswords_config_reread_interval) | Simply Swords 1.56.0 | BOTH | 1.0.49 | change |
| [`simplyswords_config_unchanged_reuse`](#simplyswords_config_unchanged_reuse) | Simply Swords 1.56.0-1.20.1 | BOTH | 1.0.30 | opt |
| [`simplyswords_footfalls_unheld_skip`](#simplyswords_footfalls_unheld_skip) | Simply Swords 1.56.0 | BOTH | 1.0.49 | opt |
| [`simplyswords_incapacitated_lockfree`](#simplyswords_incapacitated_lockfree) | Simply Swords 1.70.2 | BOTH | 1.0.49 | opt |
| [`simplyswords_loot_hook_config_scope`](#simplyswords_loot_hook_config_scope) | Simply Swords 1.56.0 | BOTH | 1.1.0 | opt |
| [`simplyswords_loot_table_name_first`](#simplyswords_loot_table_name_first) | Simply Swords 1.56.0 | BOTH | 1.0.50 | opt |
| [`simplyswords_pity_loot_deque_keep`](#simplyswords_pity_loot_deque_keep) | Simply Swords 1.70.2 | SERVER | 1.0.49 | opt |

---

### simplyswords_config_unchanged_reuse

**Since:** 1.0.30 · **Target:** Simply Swords 1.56.0-1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ConfigFetchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_c2/ConfigFetchMixin.java)

**Simply Swords: a config file whose bytes have not changed is not parsed again.** Every Simply Swords config value read (on every hit, every tick while a Magiblade is held, every Wildfire effect tick, for every runic sword in an inventory) read its json5 file, parsed all of it with Gson and converted every entry, and each entry of the wrong kind threw an exception that was caught and dropped (29 per float read of runic_effects). The file is still read on every call, so an edit is seen at once; when its bytes are the same as the last time, the values that run stored are stored again (or left as they are when nothing else was stored since) instead of reading, parsing and converting again. A changed file is read, parsed and converted by Simply Swords' own code exactly as before; missing, empty, unreadable or broken files run the original code and print the same errors. Calls are serialized, which also stops the client and server threads from writing Simply Swords' shared value tables at the same time.

**Measured:** on Simply Swords' own class with the pack's files, a float read from unique_effects took 119 us instead of 259 us and 7 KB instead of 104 KB of garbage, runic_effects 129 us instead of 233 us (3 KB instead of 59 KB), general 132 us instead of 174 us (median of 9 alternating rounds; the rest is the file read itself); 46,001 checks against the untransformed class (40,000 calls with 100 file edits, return values, printed output and the value tables in order).

---

### simplyswords_footfalls_unheld_skip

**Since:** 1.0.49 · **Target:** Simply Swords 1.56.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`HelperMethodsFootfallsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_footfalls/HelperMethodsFootfallsMixin.java)

**Simply Swords footfalls skip swords not in the main hand.** Every Simply Swords unique weapon (and Simply More's) asks for its footfall particles on every tick from every inventory slot it sits in, and Simply Swords 1.56 reads its config file from disk for that call before it checks whether the sword is in the player's main hand. Footfalls are only made for the main-hand sword, so for any other sword the switch returns before that read; the main-hand sword runs as before, and every other config reader still reads the file itself, so the settings stay current. Exact variant: Simply Swords no longer re-reads its config file for swords outside the main hand, so its warnings about a missing or broken config file (and the error an emptied file raises) come only from the calls that still read it.

**Idea:** Collections Of Optimizations (simplymore.skipUnheldFootfalls), idea text only

**Measured:** 255,517 ns and 18,848 B -> 5.1 ns and 0 B per sword outside the main hand per tick on JDK 21 (JDK 25: 238,549 ns -> 5.1 ns), Simply Swords' own read of the pack's general.json5 (about 130 us with simplyswords_config_unchanged_reuse on); median of 9 interleaved rounds on Core Ultra 9 285K

---

### simplyswords_incapacitated_lockfree

**Since:** 1.0.49 · **Target:** Simply Swords 1.70.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`IncapacitatedRegistryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_coo49/IncapacitatedRegistryMixin.java)

**Simply Swords: the incapacitation check runs without its lock.** Simply Swords asks "is this mob incapacitated?" three or four times per living entity per tick on each side. The check is a synchronized method: every call takes one shared lock (in singleplayer the client and the server thread take turns on it), and once an addon has registered an effect it also builds a stream per call. The registry only changes when an effect is registered, so the switch keeps a copy of the registered effects that registration republishes while it still holds the lock, and answers from that copy without the lock: same test, same order of the mob's effects, same answer for every mob. A check that races a registration sees the list before or after it, as with the lock. None of Simply Swords' code is copied.

**Idea:** Collections Of Optimizations (simplyswords.fastIncapacitatedCheck), idea text only

With Collections Of Optimizations: COO's simplyswords.fastIncapacitatedCheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes against Simply Swords' own untransformed class, 90,000 checks over 16 registry states identical, plus a registration race (always the before or after answer). No effect registered: 5.3 -> 0.55 ns per check, 21.5 -> 0.54 ns with two threads checking at once; effects registered: 69 ns and 216 bytes -> 16 ns and 0 bytes, 189 -> 14 ns with two threads (Core Ultra 9 285K, interleaved medians).

---

### simplyswords_pity_loot_deque_keep

**Since:** 1.0.49 · **Target:** Simply Swords 1.70.2 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`PityLootDequeKeepMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_coo49/PityLootDequeKeepMixin.java)

**Simply Swords: loot unpacking keeps its empty list.** Simply Swords wraps every loot unpacking of a chest, barrel, hopper or other loot container (it runs on every slot read and write of those containers) in a small per-thread list of the loot table being opened. Each time the list runs empty it is thrown away, so the next container access builds a new one. The switch keeps the empty list: an empty list is exactly what would be built next, so every loot table found, every container and every drop is the same. One small empty list stays per thread. None of Simply Swords' code is copied.

**Idea:** Collections Of Optimizations (simplyswords.reusePityLootDeque), idea text only

With Collections Of Optimizations: COO's simplyswords.reusePityLootDeque makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes against Simply Swords' own untransformed class, 120,000 open/close calls with nesting and empty closes identical; one container access 26.6 ns and 160 bytes -> 8.0 ns and 16 bytes (Core Ultra 9 285K, interleaved medians).

---

### simplyswords_config_reread_interval

**Since:** 1.0.49 · **Target:** Simply Swords 1.56.0 · **Side:** BOTH · **Kind:** change

**Mixin:** [`ConfigRereadWindowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_reread_c49/ConfigRereadWindowMixin.java)

**Simply Swords: config files read again at most once per interval.** Simply Swords reads and parses one of its json5 config files each time a weapon asks for one of its values (on hits, every tick while some weapons are held, every tick for each runic sword). With the switch on, a value asked again for the same file within the interval is answered from the values read last time, without touching the disk.

**Trade-off** (off by default): an edit made to a Simply Swords config file while the game runs takes effect up to the interval later.

**Value:** milliseconds between reads of the same file, default 1000 (COO's default), range 0-60000 (0 = read every time)

**Idea:** Collections Of Optimizations (simplyswords.configRereadInterval), idea text only

With Collections Of Optimizations: COO's simplyswords.configRereadInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Simply Swords' own Config with real files (Ryzen 9 3900X): 6,000 random reads of four value types from two files with edits in between: every read equals the file except reads right after an edit (237, never later than the interval: at most 25 ms at 1000, 14 ms at 50); one value read 65.89 -> 0.053 us (interval 1000) and 72.66 -> 0.053 us (interval 50) (7 rounds, interleaved, median).

**Ships switched off.** Set the key to `true` to use it.

---

### simplyswords_loot_table_name_first

**Since:** 1.0.50 · **Target:** Simply Swords 1.56.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`LootHookNameFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_loot_hooks/LootHookNameFirstMixin.java)

**Simply Swords: loot table hooks look at the table name before the config file.** Simply Swords runs four hooks for every loot table that loads. Each hook first reads a setting from its Loot config file, which Simply Swords reads from disk on every question, and only then looks at the table's name. Three hooks act only on chest tables, the fourth on chest tables and the tables of its own built-in list. With the switch the name is tested first, with the same tests, and the setting is read only for a table the hook can act on. The same pools are added to the same tables. Exact variant: the Loot config file is read only for the tables a hook can act on, not once per hook for every table that loads.

**Idea:** ours

**Measured:** starting a new world on the dedicated server, two runs per setting on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): launch to ready 103.0 s with the switch and 122.2 s without (the loot tables load before the server's own start timer). 95,466 of 100,968 hook calls skipped the config file; a run that let every hook run as shipped found 0 pools that the name test would have left out.

---

### simplyswords_loot_hook_config_scope

**Since:** 1.1.0 · **Target:** Simply Swords 1.56.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`LootHookConfigScopeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_c2/LootHookConfigScopeMixin.java)

**Simply Swords: a loot table hook reads its config file once per table.** Simply Swords' loot table hooks ask its Loot config file for several settings for every table they act on (the unique-weapon hook about 35 per chest table), and Simply Swords reads the whole file from disk again for each one. With the switch each hook call reads the file once: the later settings of the same call are answered from what that read found, through simplyswords_config_unchanged_reuse (this switch does nothing without it). The same pools are added to the same tables. Exact variant: within one hook call for one table the Loot config file is read once, not once per setting; an edit made while that one call runs is seen from the next call.

**Idea:** ours

**Measured:** starting a new world on the dedicated server on an otherwise idle Ryzen 9 3900X (12 cores, 32 GB): launch to ready 103.0 s with the switch (mean of two runs) and 106.2 s without it (105.9 s with all seven new switches off). A counting run answered 51,760 config reads inside their hook call without reading the file again.
