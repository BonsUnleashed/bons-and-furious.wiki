# L2 Hostility

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **L2 Hostility 2.5.19** (mod id `l2hostility`, with Curios API 5.14.1): its checks for a worn curio leave out a search whose answer was thrown away, and use tag keys that are already kept. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`l2hostility_curio_check_lean`](#l2hostility_curio_check_lean) | L2 Hostility 2.5.19 with Curios API 5.14.1 | BOTH | 1.0.45 | opt |

---

### l2hostility_curio_check_lean

**Since:** 1.0.45 · **Target:** L2 Hostility 2.5.19 with Curios API 5.14.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CurioCompatLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2hostility/CurioCompatLeanMixin.java)

**L2 Hostility curio checks skip unused work.** L2 Hostility asks whether an entity wears a given curio on many events (traits, curses, rings, several times per hit). Each ask ran a full first-match search over every curio slot and threw the answer away, then built a new resource location and looked up the interned tag key again for every slot type. Now the thrown-away search is left out when it can only read (Curios' own inventory classes, no slot-count change pending; otherwise it runs as before), and the slot tag keys come from curios_tag_predicate_keys' kept keys, the very key objects the lookup returns. Answers, exceptions (bad slot ids) and every other call stay the same.

**Idea:** Collections Of Optimizations (l2hostility.leanCurioItemCheck), idea text only; the pending-update condition: ours

With Collections Of Optimizations (tested 5.1): its option l2hostility.leanCurioItemCheck changes the same curio check. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on L2 Hostility's own class with Curios' real inventory classes (Core Ultra 9 285K), 6,000 inventories x items identical against the unmodified class on each side; a 10-type / 20-slot inventory 367 -> 165 ns and 528 -> 48 bytes per check (item not worn), 390 -> 174 ns (item worn in the last type).
