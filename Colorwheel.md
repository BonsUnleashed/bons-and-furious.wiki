# Colorwheel

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Colorwheel 1.3.0+mc1.20.1** (mod id `colorwheel`), both client-side. The 26 render-phase debug labels are built once and reused. Since 1.1.4 the shader programs of Create's machines that the graphics driver has not had yet are compiled side by side by several threads (Windows with an NVIDIA card). Colorwheel is LGPL-3.0; the one patched method is carried as a modified copy. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`colorwheel_parallel_program_compile`](#colorwheel_parallel_program_compile) | Colorwheel 1.3.0 | CLIENT | 1.1.4 | opt | 20.9 → 9.7 s after joining with new shaders |
| [`colorwheel_phase_labels`](#colorwheel_phase_labels) | Colorwheel 1.3.0+mc1.20.1 | CLIENT | 1.0.23 | opt | 81-141 → 1.5-9 ns per phase change |

---

### colorwheel_phase_labels

**Since:** 1.0.23 · **Side:** CLIENT · **Mixin:** [`PhaseLabelMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/colorwheel/PhaseLabelMixin.java) · **Helper:** [`bons.furious.patch.colorwheel.PhaseLabels`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/colorwheel/PhaseLabels.java)
**Patched:** `dev.djefrey.colorwheel.ClrwlDrawManager.setPhase`

**What upstream did.** Colorwheel rebuilt the debug label of its render phase with three string operations on every Flywheel phase change.

**What the patch does.** Each of the 26 labels is built once, with the same expression, and reused. The method body is otherwise Colorwheel's own (LGPL-3.0).

**What stays the same.** All 26 labels, checked against the original expression; loaded and exercised in the 1.0.23 client run.

**Measured.** 81-141 → 1.5-9 ns per phase change (1.6 MB/s of allocation before).

---

### colorwheel_parallel_program_compile

**Since:** 1.1.4 · **Target:** Colorwheel 1.3.0 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`MachinePassMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/MachinePassMixin.java), [`MachinePiecesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/MachinePiecesMixin.java), [`MachineProgramsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/MachineProgramsMixin.java), [`MachineTextMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/MachineTextMixin.java)

**Colorwheel: shader programs for Create's machines are compiled on several threads.** With a shader pack, every kind of moving machine part needs a shader program of its own. Colorwheel makes it in the middle of the frame that shows such a part for the first time, and a graphics driver that has not had the program yet needs two to three seconds for each of them, one after the other. After a change of the shader pack or of the driver a base with machines makes the game stand still for 10 to 20 seconds, soon after you have joined. With the switch the programs that one step of the picture lacks are listed first, and two or more new ones are compiled side by side by helper threads like those of oculus_parallel_program_compile (either switch works without the other). Colorwheel then makes its programs as always, and the driver has them ready. Only on Windows with an NVIDIA card and at least six processor threads, and only with Flywheel's indirect drawing, the usual one on such cards.

**Idea:** ours

**Measured:** test program with the real driver on a Ryzen 9 5900X with an RTX 3080, the eight programs of one picture: 4.6 s with seven threads instead of 18.2 s. This pack at a base with machines on a Ryzen 9 3900X with an RTX 3080, shaders the driver had never seen: the game stood still for 9.7 instead of 20.9 s after joining and for 3.6 instead of 11.5 s after an option of the shader pack was changed. Once the driver has the programs there is nothing to gain. Game runs compared 93 texts made ahead with the ones Colorwheel writes itself and found 0 differences.
