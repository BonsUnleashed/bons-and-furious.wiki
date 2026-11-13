# SomakeSpells

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **SomakeSpells 1.0.9** (mod id `somakespells`): the ids of its attribute rebalance modifiers for weapons, staves, spell books and armour are kept per key instead of being hashed again (an MD5 digest per modifier) every time such an item is asked for its attributes. One is a trade-off that ships switched off: the server skips the connection-spell bookkeeping for entities without a connection, which saves little there and costs more on connected entities. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`somakespells_balance_uuid_memo`](#somakespells_balance_uuid_memo) | Somake Spells 1.0.9 | BOTH | 1.0.49 | opt |
| [`somakespells_connection_tick_precheck`](#somakespells_connection_tick_precheck) | Somake Spells 1.0.9 | SERVER | 1.0.49 | change |

---

### somakespells_balance_uuid_memo

**Since:** 1.0.49 · **Target:** Somake Spells 1.0.9 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`SomakeBalanceUuidMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/somakespells_coo49/SomakeBalanceUuidMixin.java)

**Somake Spells: attribute rebalance ids computed once per key.** Somake Spells rebalances weapons, staves, spell books and armour by adding attribute modifiers whenever anything asks such an item for its attributes (equipment changes, tooltips, recipe viewers); every modifier id is hashed from a fixed key (an MD5 digest per modifier per call). A key seen before now gets the id the original computed for it (at most 4,096 keys are kept); new keys are hashed as before. Exact variant: a key's id is the same object on every call instead of a new equal one; every id is equal to before.

**Idea:** Collections Of Optimizations (somakespells.cacheBalanceUuids), idea text only

With Collections Of Optimizations: COO's somakespells.cacheBalanceUuids makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Somake Spells 1.0.9: 6,066 keys (66 of the mod's own kinds), 18,198 calls, every id equal to the original's; per call over the mod's 66 keys 203.2 -> 11.4 ns, 379 -> 0 bytes allocated (Ryzen 9 3900X)

---

### somakespells_connection_tick_precheck

**Since:** 1.0.49 · **Target:** Somake Spells 1.0.9 · **Side:** SERVER · **Kind:** change

**Mixin:** [`SomakeConnectionTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/somakespells_coo49/SomakeConnectionTickMixin.java)

**Somake Spells: no connection bookkeeping for entities without a connection.** Every tick, for every living entity on the server, Somake Spells reads its connection spells' records (pending cast, queued transfers, links) from the entity's saved data, building new empty records each time even for an entity that was never connected. When none of the three records exists (for a player: also no pending cast), the handler now returns at once; with any of them, and on the client, it runs as before.

**Trade-off** (off by default): against Somake Spells as shipped it saves little on entities without a connection (18.3 -> 15.9 ns per tick) and costs more on connected entities, whose records it reads first and the handler again (33.2 -> 59.4 ns), and on your own game, where the handler stops at once anyway (3.9 -> 5.8 ns per entity tick).

**Idea:** Collections Of Optimizations (somakespells.skipUnlinkedConnectionTick), idea text only

With Collections Of Optimizations: COO's somakespells.skipUnlinkedConnectionTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Somake Spells 1.0.9: 4,000 twin entity pairs in eight data states: identical saved data, writes and outcomes, 1,890 returned at once, 1,643 ran as before; the times above are medians of four fresh runs against the mod's own handler, which measured against itself stayed within 1.00 to 1.01 (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.
