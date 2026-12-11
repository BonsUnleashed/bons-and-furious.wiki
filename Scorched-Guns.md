# Scorched Guns

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Scorched Guns 0.5.5** (mod id `scguns`): a wounded Adjudicator that leaps aside no longer stops the whole server for 0.4 s; the dodge ends exactly as before, in the same tick. Only the Scorched Guns timers that count real time (fire rate, spread and barrel heat of players' guns) see 0.4 s less pass, as on any faster server. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`scguns_adjudicator_dodge_no_sleep`](#scguns_adjudicator_dodge_no_sleep) | Scorched Guns 0.5.5 | BOTH | 1.1.2 | opt |

---

### scguns_adjudicator_dodge_no_sleep

**Since:** 1.1.2 · **Target:** Scorched Guns 0.5.5 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`AdjudicatorDodgeSleepMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/scguns/AdjudicatorDodgeSleepMixin.java)

**Scorched Guns: a dodging Adjudicator no longer stops the server for 0.4 s.** When a wounded Adjudicator (Asgharian citadels, diamond steel raids, SCG Extra's Asgharian raids) leaps aside, Scorched Guns hands the server a task that first waits 0.4 s (Thread.sleep) and then ends the dodge. The server runs such a task at once, inside the tick, so the whole world stops for 0.4 s at every dodge, every few seconds while an Adjudicator below a third of its health fights. With the switch the task runs without the wait. Nothing else can touch the Adjudicator while the server thread waits, so the dodge ends exactly as before, in the same tick. Only real time differs: the Scorched Guns timers that count real time (fire rate, spread and barrel heat of players' guns) see 0.4 s less pass, as on any faster server.

**Idea:** ours

**Measured:** a dedicated server with Scorched Guns 0.5.5 and SCG Extra 4.1.0, a 2-minute fight of 40 gun-carrying mobs (about 3 of them Adjudicators), three runs each way, alternating, on a Core Ultra 9 285K: without the switch 38 to 46 ticks per run took about 0.4 s and a tick took 10.4 ms on average; with it no tick took 0.1 s, a tick took 3.6 ms on average, and 32 to 39 waits of 0.4 s were left out per run.
