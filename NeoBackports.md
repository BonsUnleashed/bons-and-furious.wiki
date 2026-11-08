# NeoBackports

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **NeoBackports 1.4.3** (mod id `neobackports`): NeoBackports copies its table of default data components once and hands that copy out again until a default is registered or overridden, instead of copying the whole table up to four times for every data component question about an item stack. The switch also covers 1.4.2, the build bundled in Starcatcher, which asks such a question for every item it draws on every frame. Callers now get the same read-only table between two registrations instead of a new, equal one each time. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`neobackports_component_defaults_memo`](#neobackports_component_defaults_memo) | NeoBackports 1.4.3 (and 1.4.2, bundled in Starcatcher) | BOTH | 1.0.49 | opt |

---

### neobackports_component_defaults_memo

**Since:** 1.0.49 · **Target:** NeoBackports 1.4.3 (and 1.4.2, bundled in Starcatcher) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`DataDefaultMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/neobackports_c49/DataDefaultMemoMixin.java)

**NeoBackports copies its component defaults once per change.** Every data component question about an item stack (has, get, get-or-default) makes NeoBackports copy its whole table of default components, up to four times per question; Starcatcher asks once per item drawn per frame. The copy is now made once and handed out again until a default is registered or overridden. Exact variant: callers get the same read-only table object between two registrations instead of a new, equal one each time.

**Idea:** Collections Of Optimizations (neobackports.cacheComponentDefaults), idea text only

With Collections Of Optimizations: COO's neobackports.cacheComponentDefaults makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on NeoBackports 1.4.3 (Core Ultra 9 285K): 20,000 mixed registrations and reads, every table handed out equal to a fresh copy (entries, order, values); one question with 50 items registered 665 -> 10 ns and 1,728 -> 0 bytes, with 2,000 items 25,161 -> 30 ns and 43,408 -> 0 bytes.
