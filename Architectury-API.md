# Architectury API

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Architectury API 9.2.14** (mod id `architectury`): events are dispatched with a plain reflective call instead of resolving a method handle again each time. Architectury is a shared library, so a saving per call is multiplied by every mod that uses it. Since 1.0.49 its network receivers are registered one at a time, so a receiver that a mod registers at the same moment as another, while Forge sets mods up on several threads, is no longer lost. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`architectury_event_dispatch`](#architectury_event_dispatch) | Architectury API 9.2.14 | BOTH | 1.0.2 | opt | **19× faster** dispatch |
| [`architectury_receiver_registration_lock`](#architectury_receiver_registration_lock) | Architectury 9.2.14 | BOTH | 1.0.49 | fix | 250 receivers lost in 120 runs on 8 threads before, none after |

---

### architectury_event_dispatch

**Since:** 1.0.2 · **Script (1.0.19 and earlier):** `bons_and_furious-EventFactory.js`
**Patched:** `dev.architectury.event.EventFactory.invokeMethod`
**Mixin (since 1.0.20):** [`EventFactoryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/architectury/EventFactoryMixin.java)

**What upstream did.** Architectury dispatches every listener call through `MethodHandles.lookup().unreflect(method).bindTo(listener).invokeWithArguments(args)` — re-resolving a `MethodHandle` for **every listener on every event**, with no cache. In the reference pack the server tick alone fires this about 73,000 times per second (34 dimensions × 54 `LevelTick` subscribers × 2 phases × 20 tps), and Spark attributed 4.9–10.5 % of server-thread time to this dispatch.

**What the patch does.** Calls `method.invoke(listener, args)` directly. `Method.invoke`'s cached accessor makes the call fast on Java 17/21 without any handle cache of its own. `InvocationTargetException` is unwrapped so the listener's own exception is rethrown unchanged.

**What stays the same.** Listener order, arguments and exception behaviour are identical.

**With Collections Of Optimizations** (tested 4.4, since 1.0.27). Its option `architectury.directEventDispatch` makes the same change. While that option is on, this control steps aside; while it is off, this control applies and leaves COO's copy out, so only one copy runs. See [[Compatibility and target versions]].

**Measured.** **649 → 34 ns per invocation (19×)** in a 2,000,000-call JDK 17 harness. After installation, the client render-thread share of Architectury dispatch measured 0.39 %.

**Since 1.1.0.1** this control steps aside, with one log line, while ModernFix 5.28.8 or later applies its own copy of the same change (ModernFix's `architectury_event_dispatch`, a BETA feature that is on only with `stability_level=BETA` in `config/modernfix-mixins.properties`). Before, both replaced the same method and Mixin kept only one of them.

---

### architectury_receiver_registration_lock

**Since:** 1.0.49 · **Target:** Architectury 9.2.14 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`NetworkManagerImplLockMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/architectury_mop49/NetworkManagerImplLockMixin.java)

**Architectury network receivers are kept when mods register them at the same time.** Forge constructs and sets up mods on several threads at once, and mods register their Architectury network receivers while it does. Architectury keeps the receivers and their packet transformers in plain HashMaps, so two registrations at the same moment can lose one of them (its packets then arrive with no receiver) or damage the map. With this switch the two register methods run one at a time. Fix: registrations made at the same moment are all kept, as when they are made one after another; one thread sees no difference.

**Idea:** Collections Of Optimizations (an always-on change of the same methods, known by name only), idea text only

With Collections Of Optimizations: COO's MixinNetworkManagerConcurrentMaps makes the same change; whenever COO's own mixin plugin applies it this switch steps aside, otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class, 8 threads registering 2,000 receivers each, 120 times: without the switch 2 runs lost receivers (250 in all), with it none; one thread, 200 rounds of 300 registrations with repeats: the same maps; one registration 5.26 -> 5.47 us, start-up only (Ryzen 9 3900X).
