# Integrated Villages

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Integrated Villages 1.3.2** (mod id `integrated_villages`), server-side: the processor that swaps a village placeholder for a random workstation adds the whole candidate set to one shared list for every workstation it places, so the list grows for as long as the server runs, and two world generation threads using it at once can throw an error out of chunk generation. With the switch each placement builds and picks from a list of its own, and every candidate keeps the same chance. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`integratedvillages_workstation_pick_local`](#integratedvillages_workstation_pick_local) | Integrated Villages 1.3.2 | SERVER | 1.0.49 | fix |

---

### integratedvillages_workstation_pick_local

**Since:** 1.0.49 · **Target:** Integrated Villages 1.3.2 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`WorkstationPickLocalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/integratedvillages_coo49/WorkstationPickLocalMixin.java)

**Integrated Villages: workstation picks no longer pile up or collide between threads.** The structure processor that swaps a village placeholder for a random workstation keeps its candidate blocks in a list on the processor and appends the whole candidate set to it for every workstation it places, for as long as the server runs (the generic type also searches the growing list to drop the composter again, so every placement gets slower). One processor serves every world generation thread, so two chunks placing workstations at the same time add to and read the same list without a lock, which can throw an error out of chunk generation. Fix: each placement builds its candidates in a list of its own, exactly the list the processor's first placement built, and picks from it with the mod's own freshly seeded random source; the shared list stays empty. Every candidate keeps the same chance (the old list only held equal copies of the same candidates), and the pick was never tied to the world seed.

**Idea:** Collections Of Optimizations (integratedvillages.isolateWorkstationPicks), idea text only

With Collections Of Optimizations: COO's integratedvillages.isolateWorkstationPicks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Integrated Villages 1.3.2 (Ryzen 9 3900X): every workstation type, with integration on and off and ten sets of loaded integration mods: each placement built the first placement's candidates, every pick was a candidate, picks stayed uniform and the shared list stayed empty (25,464 checks, 0 failures). Eight threads on one processor: 215 errors and lost entries without the switch, none with it. 500 generic placements (every integration mod loaded) after 1,000 earlier ones averaged 130.7 -> 0.58 microseconds each, after 10,000 earlier ones 1,057 -> 0.70 microseconds.
