# AllTheLeaks

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **All The Leaks 1.1.3 (1.1.4 identical)** (mod id `alltheleaks`): its tracker files dead references by their own identity instead of piling them all into one slot, which after long travel at a high render distance could stall a frame. Where its leak summary is not shown on the debug screen, as on a dedicated server, the summary is rebuilt only for the log that reads it. Two are trade-offs that ship switched off: crash reports skip a forced garbage collection that freezes the game for a moment, and the collection when a world closes runs in the background, so leaving a world does not wait for it. Either way a leak list can count objects that were about to be collected. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`alltheleaks_crash_report_gc_skip`](#alltheleaks_crash_report_gc_skip) | AllTheLeaks 1.1.3 (1.1.4 identical) | CLIENT | 1.0.49 | change |
| [`alltheleaks_dead_ref_hash_spread`](#alltheleaks_dead_ref_hash_spread) | AllTheLeaks 1.1.3 (1.1.4 identical) | BOTH | 1.0.49 | opt |
| [`alltheleaks_unread_summary_skip`](#alltheleaks_unread_summary_skip) | AllTheLeaks 1.1.3 (1.1.4 identical) | BOTH | 1.0.49 | opt |
| [`alltheleaks_world_close_gc_background`](#alltheleaks_world_close_gc_background) | AllTheLeaks 1.1.3 (1.1.4 identical) | BOTH | 1.0.49 | change |

---

### alltheleaks_dead_ref_hash_spread

**Since:** 1.0.49 · **Target:** AllTheLeaks 1.1.3 (1.1.4 identical) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TrackableStrategyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alltheleaks_c49/TrackableStrategyMixin.java)

**AllTheLeaks' tracker no longer piles dead entries into one slot.** AllTheLeaks keeps a weak reference to every chunk, world and player it watches (every chunk that unloads adds one). Once the object is gone, its reference was filed under the same hash as every other dead one, so each growth of the tracker had to line all of them up one after the other, and new entries landing in that line had to walk to its end: after long travel at a high render distance one insert could stall a frame. Dead references now spread out by their own identity; live ones are filed exactly as before. Exact variant: leak counts and every answer about a live object stay the same; only the order in which a summary lists the classes of one base class can differ (it also changes at every clean-up of the tracker).

**Idea:** Collections Of Optimizations (alltheleaks.pruneDeadReferences), idea text only; the hash fix (instead of a pruning timer) is ours

**Measured:** offline on AllTheLeaks 1.1.3 (Ryzen 9 3900X): 400,000 inserts, deaths, trims and look-ups gave the same live content and the same answers on and off; 100,000 references half of them dead, then 100,000 inserts: 1,351 -> 33 ms in all, the slowest single insert 1,258 -> 15 ms, the clean-up 4,837 -> 25 ms.

---

### alltheleaks_unread_summary_skip

**Since:** 1.0.49 · **Target:** AllTheLeaks 1.1.3 (1.1.4 identical) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ReportTaskMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alltheleaks_c49/ReportTaskMixin.java), [`ReportManagerTasksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alltheleaks_c49/ReportManagerTasksMixin.java)

**AllTheLeaks rebuilds its leak summary only when something reads it.** Every 5 seconds AllTheLeaks walks every tracked object to rebuild a leak summary that only its debug screen line and its 10-minute log ever read. Where there is no debug screen line (a dedicated server, or a client with showSummaryOnDebugScreen off), a rebuild is now left out whenever another rebuild comes before the next log; the log gets a summary built at exactly the same moment as before. Clients that show the summary on the debug screen keep every rebuild. force_refresh, the memory warning and crash reports build their own summary as before.

**Idea:** Collections Of Optimizations (alltheleaks.lazyLeakSummary), idea text only

**Measured:** offline on AllTheLeaks 1.1.3 (Ryzen 9 3900X): 60,000 ticks with log intervals from 50 to 12,000 ticks, as a dedicated server and as a client with the setting off and on: every log line the same; on a dedicated server with the default intervals 589 of 594 rebuilds left out, 6,670 -> 77 ns per tick on average with 20,000 tracked objects.

---

### alltheleaks_crash_report_gc_skip

**Since:** 1.0.49 · **Target:** AllTheLeaks 1.1.3 (1.1.4 identical) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`CrashReportGcMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alltheleaks_c49/CrashReportGcMixin.java)

**Crash reports skip AllTheLeaks' forced garbage collection.** On every second crash report AllTheLeaks forces a full garbage collection so that its leak list counts only objects that are really alive; mods that catch errors and keep running write crash reports during play, and each forced collection freezes the game for a moment (half a second or more in a big pack). With the switch on it is skipped. The switch only works on the client and in singleplayer: on a dedicated server the class it changes cannot be rewritten (its code names client classes), so a dedicated server keeps AllTheLeaks' collection as it is.

**Trade-off** (off by default): the crash report's leak list can count objects that were about to be collected, and its "Explicit GC Last Run" line shows the older time. Nothing else changes.

**Idea:** Collections Of Optimizations (alltheleaks.skipCrashReportGc), idea text only

With Collections Of Optimizations: COO's alltheleaks.skipCrashReportGc makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on AllTheLeaks 1.1.3 (Ryzen 9 3900X): four crash reports, the same sections; forced collections 4 -> 0, 129 -> 3 ms in all.

**Ships switched off.** Set the key to `true` to use it.

---

### alltheleaks_world_close_gc_background

**Since:** 1.0.49 · **Target:** AllTheLeaks 1.1.3 (1.1.4 identical) · **Side:** BOTH · **Kind:** change

**Mixin:** [`WorldCloseGcMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alltheleaks_c49/WorldCloseGcMixin.java)

**AllTheLeaks' world-close garbage collection runs in the background.** When a world closes, AllTheLeaks forces a full garbage collection and then clears its dead references, and leaving a single-player world waits for both (2.5 s measured here on the client). With the switch on both still run, in the same order, on a background thread, so the world closes without waiting.

**Trade-off** (off by default): for the second or so the collection takes, a leak summary or /atl force_refresh can still count objects it is clearing.

**Idea:** Collections Of Optimizations (alltheleaks.skipServerStopGc), idea text only; keeping the collection (on another thread) instead of skipping it is ours

With Collections Of Optimizations: COO's alltheleaks.skipServerStopGc makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on AllTheLeaks 1.1.3 with 50,000 tracked objects, a third of them garbage: the closing thread waited 119 ms without the switch and 69 ms with it in one run, 66 -> 0 ms in another (the collection still pauses every thread while it runs); afterwards both trackers held the same 33,333 live entries.

**Ships switched off.** Set the key to `true` to use it.
