# Corpse

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Corpse 1.20.1-1.0.23** (mod id `corpse`): every corpse checks whether its stored items are all gone with plain loops instead of four new streams on every server tick, with the same answer. One is a fix: the clean-up of expired death files that every player death starts runs on one background thread, one after another, instead of on a new thread per death, so deaths close together no longer print "file not found" and "file in use" stack traces. One is a trade-off that ships switched off: that clean-up runs at most once per interval (300 seconds by default), so expired death files can stay on disk until the first death after it. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`corpse_death_sweep_interval`](#corpse_death_sweep_interval) | Corpse 1.20.1-1.0.23 | SERVER | 1.0.49 | change |
| [`corpse_death_sweep_single_worker`](#corpse_death_sweep_single_worker) | Corpse 1.20.1-1.0.23 | SERVER | 1.0.49 | fix |
| [`corpse_idle_scan_streamless`](#corpse_idle_scan_streamless) | Corpse 1.20.1-1.0.23 | BOTH | 1.0.49 | opt |

---

### corpse_idle_scan_streamless

**Since:** 1.0.49 · **Target:** Corpse 1.20.1-1.0.23 · **Side:** BOTH (the corpse tick runs on the server) · **Kind:** opt

**Mixin:** [`CorpseIdleScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/corpse_coo49/CorpseIdleScanMixin.java)

**Corpse: corpses check their stored items without streams.** Every corpse asks on every server tick whether its stored items are all gone, through four new streams over the main inventory, armour, off hand and the extra items (curios, backpacks); a looted corpse walks all of them every tick. The switch answers with plain loops over the same lists in the same order, stopping at the same first item, so the answer is the same; only the stream objects go.

**Idea:** Collections Of Optimizations (corpse.idleScanInterval), idea text only

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X): 20,000 random corpses (empty, one item anywhere, random fill) gave the same answers to all three checks with the switch on and off, 60,002 checks; the tick's check of an emptied corpse 811.7 -> 37.9 ns and 608 -> 0 bytes.

---

### corpse_death_sweep_single_worker

**Since:** 1.0.49 · **Target:** Corpse 1.20.1-1.0.23 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`CorpseSweepWorkerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/corpse_coo49/CorpseSweepWorkerMixin.java)

**Corpse: old death files are swept by one background thread.** On every player death Corpse starts a new thread that reads every stored death file older than its maximum age and deletes the expired ones. Deaths close together run several of these at once over the same files: they trip over each other and print "file not found" and "file in use" stack traces to the log. With the switch the sweeps run one after another on one background thread, and a death that arrives while a sweep is still waiting adds nothing (the waiting sweep starts later and deletes everything the new one would have). The same death files are deleted, with the same log lines, by Corpse's own code.

**Idea:** Collections Of Optimizations (corpse.deathSweepInterval), idea text only

With Collections Of Optimizations: COO's corpse.deathSweepInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X), 1,200 death files (800 expired), 24 deaths in a row, three repeats: without the switch 24 threads, 1 to 3 stack traces, 9.1 to 9.4 seconds; with it 2 sweeps on 1 thread, no stack trace, 4.2 to 4.6 seconds; the same 400 files left every time.

---

### corpse_death_sweep_interval

**Since:** 1.0.49 · **Target:** Corpse 1.20.1-1.0.23 · **Side:** SERVER · **Kind:** change

**Mixin:** [`CorpseSweepIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/corpse_coo49/CorpseSweepIntervalMixin.java)

**Corpse: sweep old death files at most once per interval.** Every player death makes Corpse read through all stored death files to delete the expired ones. With the switch a death that comes within the interval after the last sweep request of the server asks for no sweep.

**Trade-off** (off by default): death files that have expired can stay on disk (and in the death history) until the first death after the interval; with no further deaths, until the next one. Nothing else changes.

**Value:** seconds between sweeps, default 300 (COO's default), range 1-86400

**Idea:** Collections Of Optimizations (corpse.deathSweepInterval), idea text only

With Collections Of Optimizations: COO's corpse.deathSweepInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X, Ryzen 9 3900X): at 300 seconds, 7 deaths within half a second gave 1 sweep and 6 skipped; at 1 second, 8 deaths over 3.5 seconds gave 4 sweeps exactly as the interval says; the expired files were deleted by the first sweep either way; switched off, every death asks for its sweep as before.

**Ships switched off.** Set the key to `true` to use it.
