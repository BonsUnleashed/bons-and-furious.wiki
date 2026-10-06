# Simply Swords

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 169-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Simply Swords 1.56.0-1.20.1** (mod id `simplyswords`): a config file whose bytes have not changed is not parsed again. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`simplyswords_config_unchanged_reuse`](#simplyswords_config_unchanged_reuse) | Simply Swords 1.56.0-1.20.1 | BOTH | 1.0.30 | opt |

---

### simplyswords_config_unchanged_reuse

**Since:** 1.0.30 · **Target:** Simply Swords 1.56.0-1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ConfigFetchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/simplyswords_c2/ConfigFetchMixin.java)

**Simply Swords: a config file whose bytes have not changed is not parsed again.** Every Simply Swords config value read (on every hit, every tick while a Magiblade is held, every Wildfire effect tick, for every runic sword in an inventory) read its json5 file, parsed all of it with Gson and converted every entry, and each entry of the wrong kind threw an exception that was caught and dropped (29 per float read of runic_effects). The file is still read on every call, so an edit is seen at once; when its bytes are the same as the last time, the values that run stored are stored again (or left as they are when nothing else was stored since) instead of reading, parsing and converting again. A changed file is read, parsed and converted by Simply Swords' own code exactly as before; missing, empty, unreadable or broken files run the original code and print the same errors. Calls are serialized, which also stops the client and server threads from writing Simply Swords' shared value tables at the same time.

**Measured:** on Simply Swords' own class with the pack's files, a float read from unique_effects took 119 us instead of 259 us and 7 KB instead of 104 KB of garbage, runic_effects 129 us instead of 233 us (3 KB instead of 59 KB), general 132 us instead of 174 us (median of 9 alternating rounds; the rest is the file read itself); 46,001 checks against the untransformed class (40,000 calls with 100 file edits, return values, printed output and the value tables in order).
