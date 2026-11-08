# Fluidium

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Fluidium 1.20.1-1.4.0 (with FTB Chunks 2001.3.8 for one control)** (mod id `fluidium`): the FTB Chunks claim check that Fluidium makes before every fluid update, hundreds to thousands of times per tick near waterfalls and lava, is answered from memory per chunk until a claim is added or removed. One is a gameplay fix that ships switched off: after a portal trip, the dimension the player left stops treating the spot they left as near a player, so fluids there go back to Fluidium's random update delay instead of updating every time. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`fluidium_claim_lookup_memo`](#fluidium_claim_lookup_memo) | Fluidium 1.20.1-1.4.0 with FTB Chunks 2001.3.8 | BOTH | 1.0.49 | opt |
| [`fluidium_departed_dimension_refresh`](#fluidium_departed_dimension_refresh) | Fluidium 1.20.1-1.4.0 | BOTH | 1.0.49 | change |

---

### fluidium_claim_lookup_memo

**Since:** 1.0.49 · **Target:** Fluidium 1.20.1-1.4.0 with FTB Chunks 2001.3.8 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ClaimLookupMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fluidium_coo49/ClaimLookupMemoMixin.java), [`FtbClaimEpochMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fluidium_coo49/FtbClaimEpochMixin.java)

**Fluidium: FTB Chunks claim answers are kept per chunk until a claim changes.** Before every fluid update Fluidium asks FTB Chunks whether the chunk is claimed: a new chunk key object and a lookup in FTB's claim map, hundreds to thousands of times per tick near waterfalls and lava. With the switch on the answer is kept per chunk and reused while FTB Chunks' claim manager is the same and no claim was added or removed since (every claim and unclaim moves a counter that retires all kept answers). Open Parties and Claims, asked after a "not claimed" answer, is asked as before. The switch checks once that FTB Chunks keeps its claims as expected (no other code writes them) and otherwise leaves Fluidium as shipped.

**Idea:** Collections Of Optimizations (fluidium.cacheClaimLookups), idea text only

With Collections Of Optimizations: COO's fluidium.cacheClaimLookups makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fluidium's and FTB Chunks' own classes, 60 claims: 26.7 ns and 72 bytes -> 7.5 ns and 0 bytes per lookup with fluids in 81 chunks, 17.4 ns -> 9.1 ns spread over 1,600 chunks; 85,147 lookups through claims, unclaims, new claim managers and unloads gave FTB's own answers, Open Parties and Claims asked exactly as often (Core Ultra 9 285K).

---

### fluidium_departed_dimension_refresh

**Since:** 1.0.49 · **Target:** Fluidium 1.20.1-1.4.0 · **Side:** BOTH · **Kind:** change

**Mixin:** [`DepartedDimensionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fluidium_coo49/DepartedDimensionMixin.java)

**Fluidium: the dimension a player leaves stops treating his old surroundings as near a player.** Fluidium updates fluids near players every time and lets fluids elsewhere skip updates at random. When a player changes dimension it refreshes its list of player areas only in the dimension he arrives in; the one he left keeps his old area until another player there moves, so fluids around the spot he left keep updating every time. With the switch on the dimension he left refreshes its list on its next tick as well.

**Gameplay fix** (off by default): after a portal trip, fluids around the spot the player left go back to Fluidium's random update delay. Nothing is saved or sent differently.

**Idea:** Collections Of Optimizations (fluidium.refreshDepartedDimension), idea text only

With Collections Of Optimizations: COO's fluidium.refreshDepartedDimension makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Fluidium's own player-area code, 3,600 portal trips in 300 random worlds: with the switch the dimension left has exactly the areas of the players still there (31 chunks on average per trip back to the random delay; a lone player's area is 25), the dimension entered and the third dimension the same as without it (Core Ultra 9 285K).

**Ships switched off.** Set the key to `true` to use it.
