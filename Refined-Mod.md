# Refined Mod

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Refined Mod 1.1.6** (mod id `refined_mod`): clients leave it to the server to put out fire and turn lava into cobblestone around a tidal wave, so they no longer write made-up air or cobblestone blocks, at their own interpolated wave position, that stay on screen until the block is next updated. Two are gameplay fixes that ship switched off: a level 1 Hunter's Mark no longer lowers the damage of the marked hits once the caster's spell power is above 2, and a storm blade whose caster is gone vanishes at its first hit instead of sending sparks and hitting again every tick until its second of life is over. Two are trade-offs that ship switched off: an option for server admins stops tidal waves from putting out fire and turning lava into cobblestone, and a wave looks for fire and lava again only after it enters a new block, so fire or lava that appears beside a wave still standing in one block is left until it moves on. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`refinedmod_hunters_mark_bonus_floor`](#refinedmod_hunters_mark_bonus_floor) | Refined Mod 1.1.6 | BOTH | 1.0.49 | change |
| [`refinedmod_storm_blade_ownerless_discard`](#refinedmod_storm_blade_ownerless_discard) | Refined Mod 1.1.6 | SERVER | 1.0.49 | change |
| [`refinedmod_wave_terraforming_off`](#refinedmod_wave_terraforming_off) | Refined Mod 1.1.6 | BOTH | 1.0.49 | change |
| [`refinedmod_wave_terrain_scan_lean`](#refinedmod_wave_terrain_scan_lean) | Refined Mod 1.1.6 | BOTH | 1.0.49 | change |
| [`refinedmod_wave_terrain_server_only`](#refinedmod_wave_terrain_server_only) | Refined Mod 1.1.6 | CLIENT | 1.0.49 | fix |

---

### refinedmod_hunters_mark_bonus_floor

**Since:** 1.0.49 · **Target:** Refined Mod 1.1.6 · **Side:** BOTH · **Kind:** change

**Mixin:** [`RefinedHuntersMarkBonusMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/refinedmod_coo49/RefinedHuntersMarkBonusMixin.java)

**RefinedRain's Spells (Refined Mod): a level 1 Hunter's Mark never lowers the damage of the marked hits.** The mark's damage bonus is ((spell level - 2) x spell power + 2) x 10 percent, which drops below zero for a level 1 mark once the caster's spell power is above 2: the "bonus" then lowers the marked hits' damage, and the spell's description shows the negative number.

**Gameplay fix** (off by default): a negative bonus counts as 0; every other bonus stays exactly as it is.

**Idea:** Collections Of Optimizations (refinedmod.clampHuntersMarkBonus), idea text only

With Collections Of Optimizations: COO's refinedmod.clampHuntersMarkBonus makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Refined Mod's own handler, 336 spell level and spell power cases: the 72 negative bonuses became 0 (a level 1 mark at spell power 3: damage x 0.9 -> x 1.0), the other 264 answers identical to the last bit (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.

---

### refinedmod_storm_blade_ownerless_discard

**Since:** 1.0.49 · **Target:** Refined Mod 1.1.6 · **Side:** SERVER · **Kind:** change

**Mixin:** [`RefinedStormBladeOwnerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/refinedmod_coo49/RefinedStormBladeOwnerMixin.java)

**RefinedRain's Spells (Refined Mod): a storm blade whose caster is gone vanishes at its first hit.** When a storm blade's caster is no longer there (logged out, unloaded, in another dimension) the blade can hurt nothing, yet at every hit it sends its impact sparks to all players and flies on, re-hitting every tick until its second of life is over.

**Gameplay fix** (off by default): such a blade is removed at its first hit, without sparks; a caster who comes back within that second no longer gets the blade's later hits.

**Idea:** Collections Of Optimizations (refinedmod.discardOwnerlessStormBlade), idea text only

With Collections Of Optimizations: COO's refinedmod.discardOwnerlessStormBlade makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Refined Mod's own collider, 400 hits: the 124 with a living caster identical with and without the switch; the 276 without one sparked and kept the blade without the switch and removed it without sparks with it (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.

---

### refinedmod_wave_terrain_server_only

**Since:** 1.0.49 · **Target:** Refined Mod 1.1.6 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`RefinedWaveClientTerrainMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/refinedmod_coo49/RefinedWaveClientTerrainMixin.java)

**RefinedRain's Spells (Refined Mod): tidal waves change fire and lava blocks on the server only.** A tidal wave puts out fire and turns lava into cobblestone around itself every tick, on the server and on every client. A client does it at its own, interpolated wave position, so it can write air or cobblestone the server never writes, and those made-up blocks stay on screen until the block is next updated. Fix: clients leave the blocks to the server, whose changes reach them as block updates, so the client world stays the server's.

**Idea:** Collections Of Optimizations (refinedmod.skipClientWaveTerrain), idea text only

With Collections Of Optimizations: COO's refinedmod.skipClientWaveTerrain makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Refined Mod's own wave: in 400 random fire and lava layouts (241 with blocks to change) every server-side change as before and none written on the client; the client's two sweeps per wave tick 4,959.5 ns and 3,728 bytes -> 9.8 ns and 0 bytes (Ryzen 9 3900X).

---

### refinedmod_wave_terraforming_off

**Since:** 1.0.49 · **Target:** Refined Mod 1.1.6 · **Side:** BOTH · **Kind:** change

**Mixin:** [`RefinedWaveTerraformingOffMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/refinedmod_coo49/RefinedWaveTerraformingOffMixin.java)

**RefinedRain's Spells (Refined Mod): tidal waves no longer put out fire or turn lava into cobblestone.** A tidal wave rewrites the blocks around itself every tick: fire becomes air within 1 block, lava becomes cobblestone within 2 blocks, with plain block writes that skip break and place events and claim protection.

**Trade-off** (off by default): an option for server admins: tidal waves leave fire and lava as they are; their damage and push are unchanged.

**Idea:** Collections Of Optimizations (refinedmod.disableWaveTerraforming), idea text only

With Collections Of Optimizations: COO's refinedmod.disableWaveTerraforming makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Refined Mod's own wave: 400 random fire and lava layouts on a server and a client (241 with blocks to change), no block written with the switch; the two sweeps per wave tick 4,959.5 ns -> 9.8 ns (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.

---

### refinedmod_wave_terrain_scan_lean

**Since:** 1.0.49 · **Target:** Refined Mod 1.1.6 · **Side:** BOTH · **Kind:** change

**Mixin:** [`RefinedWaveLeanScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/refinedmod_coo49/RefinedWaveLeanScanMixin.java)

**RefinedRain's Spells (Refined Mod): a tidal wave looks for fire and lava again only when it enters a new block.** Every tick of its 10 to 16 tick life a tidal wave reads the 152 blocks around itself for fire and lava, though at 0.15 blocks a tick it stays in the same block for several ticks and finds the cube it has already cleared. With the switch each of its two sweeps runs again only after the wave has entered a new block.

**Trade-off** (off by default): fire or lava that appears around a wave while it is still in the same block (fire spreading, lava flowing or placed there) is left until the wave moves into the next block, or for good if it never does.

**Idea:** Collections Of Optimizations (refinedmod.leanWaveTerrainScan), idea text only

With Collections Of Optimizations: COO's refinedmod.leanWaveTerrainScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Refined Mod's own wave, 600 wave lives: 75 percent of the block reads left out; the sweeps of one 16-tick wave life 114.5 -> 40.1 microseconds; every world identical after every tick unless fire or lava was added while the wave stood still (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
