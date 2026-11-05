# Text Animator

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Text Animator 2.5.4** (mod id `textanimator`): tags it would reject (every chat line such as `<Player> hi`) and tag parameters that are not numbers no longer throw an exception with a full stack trace for every drawn string. That switch carries a modified copy of Text Animator's `Effect.create` (Apache License 2.0). Since 1.0.49 a trade-off that ships switched off leaves out typewriter tags it would reject without throwing an exception every frame, but every well-formed typewriter tag then pays for the extra check. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`textanimator_parse_prechecks`](#textanimator_parse_prechecks) | Text Animator 2.5.4 | BOTH | 1.0.45 | opt |
| [`textanimator_typewriter_prechecks`](#textanimator_typewriter_prechecks) | Text Animator 2.5.4 | BOTH | 1.0.49 | change |

---

### textanimator_parse_prechecks

**Since:** 1.0.45 · **Target:** Text Animator 2.5.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TextAnimatorIterateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/number_prechecks/TextAnimatorIterateMixin.java)

**Text Animator tags without exceptions.** Text Animator sends every drawn string through its tag parser each frame; a '&lt;...>' whose first word is not an effect (every chat line "&lt;Player> hi") and every non-numeric tag parameter (colours like c=#ff8800) throw and discard an exception with a full stack trace. Tags it would reject now go into the same catch block without a stack trace, and non-numeric parameters are kept as text without one; the same effects and characters come out.

**Idea:** Collections Of Optimizations (textanimator.parseParamsWithoutExceptions, skipUnknownEffectTags), idea text only

With Collections Of Optimizations (tested 5.1): its options textanimator.parseParamsWithoutExceptions, skipUnknownEffectTags and skipIdleTypewriterProbe (one mixin) change the same effect parsing. While any of them is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** chat line 717 -> 67 ns, colour-parameter tag 1,587 -> 385 ns, numeric-only tags unchanged (293 -> 292 ns); 40,036 end-to-end text renders identical (Core Ultra 9 285K, JDK 25)

---

### textanimator_typewriter_prechecks

**Since:** 1.0.49 · **Target:** Text Animator 2.5.4 · **Side:** BOTH · **Kind:** change

**Mixin:** [`TextAnimatorTypewriterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/number_prechecks/TextAnimatorTypewriterMixin.java)

**Text Animator: typewriter tags it would reject are left out without an exception.** For every drawn text that starts with "&lt;typewriter", Text Animator parses the tag and throws away whatever goes wrong, so a tag it rejects ("&lt;typewriterX>", or a value like speed=fast) throws and discards an exception with a full stack trace each time the text is drawn, which is every frame while it is shown. With this switch such a tag goes the same way without the exception, through the same checks as textanimator_parse_prechecks; the same effects come out.

**Trade-off** (off by default): the check in front of the parser costs every well-formed typewriter tag time (52 -> 62 ns for a bare tag, 278 -> 344 ns with a number), so it only pays off with tags Text Animator rejects.

**Idea:** Collections Of Optimizations (textanimator.stacklessEffectErrors), idea text only

With Collections Of Optimizations: COO's textanimator.stacklessEffectErrors makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a tag with an unknown type 1,163 -> 56 ns, one with a text value 1,683 -> 338 ns per drawn text (3,261 -> 174 and 3,793 -> 350 ns 60 calls deep); 20,000 random texts (well-formed, with numbers and text values, unclosed, unknown types) found the same effects (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.
