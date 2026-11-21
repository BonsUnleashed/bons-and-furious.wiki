# Too Many Glyphs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Too Many Glyphs 1.20.1-2.3.2.12345** (mod id `toomanyglyphs`), client-side: the beams of the Ray and Chaining glyphs share a budget of ray particles per client tick (1,024 by default), so a Chaining cast that links 64 blocks no longer asks your client for about four thousand particles at once. It is a trade-off that ships switched off: on a tick over the budget the last beams are not drawn; the spell still hits everything it hit before. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`toomanyglyphs_ray_particle_budget`](#toomanyglyphs_ray_particle_budget) | Too Many Glyphs 1.20.1-2.3.2.12345 | CLIENT | 1.0.49 | change |

---

### toomanyglyphs_ray_particle_budget

**Since:** 1.0.49 · **Target:** Too Many Glyphs 1.20.1-2.3.2.12345 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`TmgRayBudgetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/toomanyglyphs_coo49/TmgRayBudgetMixin.java)

**Too Many Glyphs: a per-tick budget for ray particles.** The Ray and Chaining glyphs draw every beam as one glowing particle per sixteenth of a block (an eighth near your view), and a Chaining cast sends one beam for every link, all in the same tick: a cast that links 64 blocks asks your client for about four thousand particles at once. The switch counts the ray particles of the current client tick: a beam is drawn exactly as the mod draws it while that count is below the value, and every later beam of the same tick is skipped whole.

**Trade-off** (off by default): on a tick with more ray particles than the value, the last beams of that tick are not drawn. Only the drawing changes: the spell hits everything it hit before. None of Too Many Glyphs' code is copied.

**Value:** ray particles per client tick, default 1024 (COO's default), range 1-1000000

**Idea:** Collections Of Optimizations (toomanyglyphs.rayParticleBudget), idea text only

With Collections Of Optimizations: COO's toomanyglyphs.rayParticleBudget makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real packet handler with the game's particle calls recorded: 600 client ticks of random beams, 1,302 beams drawn exactly as the original (same positions and velocities), the 6,779 later beams of the 376 ticks over the budget skipped whole (665,174 checks, 0 failures; at a budget of 2: 131,303 checks, 0 failures); a 64-link chained cast 180.6 us, 1,217 KB, 4,200 particles -> 54.4 us, 314 KB, 1,075 particles (Core Ultra 9 285K; 15 rounds, interleaved, median).

**Ships switched off.** Set the key to `true` to use it.
