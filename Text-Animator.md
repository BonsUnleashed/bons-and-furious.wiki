# Text Animator

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Text Animator 2.5.4** (mod id `textanimator`): tags it would reject (every chat line such as `<Player> hi`) and tag parameters that are not numbers no longer throw an exception with a full stack trace for every drawn string. It carries a modified copy of Text Animator's `Effect.create` (Apache License 2.0). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`textanimator_parse_prechecks`](#textanimator_parse_prechecks) | Text Animator 2.5.4 | BOTH | 1.0.45 | opt |

---

### textanimator_parse_prechecks

**Since:** 1.0.45 · **Target:** Text Animator 2.5.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TextAnimatorIterateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/number_prechecks/TextAnimatorIterateMixin.java)

**Text Animator tags without exceptions.** Text Animator sends every drawn string through its tag parser each frame; a '&lt;...>' whose first word is not an effect (every chat line "&lt;Player> hi") and every non-numeric tag parameter (colours like c=#ff8800) throw and discard an exception with a full stack trace. Tags it would reject now go into the same catch block without a stack trace, and non-numeric parameters are kept as text without one; the same effects and characters come out.

**Idea:** Collections Of Optimizations (textanimator.parseParamsWithoutExceptions, skipUnknownEffectTags), idea text only

With Collections Of Optimizations (tested 5.1): its options textanimator.parseParamsWithoutExceptions, skipUnknownEffectTags and skipIdleTypewriterProbe (one mixin) change the same effect parsing. While any of them is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** chat line 717 -> 67 ns, colour-parameter tag 1,587 -> 385 ns, numeric-only tags unchanged (293 -> 292 ns); 40,036 end-to-end text renders identical (Core Ultra 9 285K, JDK 25)
