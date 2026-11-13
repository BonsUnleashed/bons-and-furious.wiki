# Macabre: Call of False Prophets

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Macabre: Call of False Prophets 1.0.0** (mod id `macabre`): its animation handler, which runs for every living entity on every tick and tests it against 122 animated entity classes, returns at its first check for entities that are not GeckoLib entities. Its held-item animation handler, which runs twice a tick for every player, first checks the held stacks themselves for a GeckoLib item and returns without copying both hands when there is none. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`macabre_animation_entity_guard`](#macabre_animation_entity_guard) | Macabre 1.0.0 (same handler in 0.9.2; 0.8.4 also accepted) | BOTH | 1.0.49 | opt |
| [`macabre_item_animation_idle`](#macabre_item_animation_idle) | Macabre 1.0.0 (same class in 0.9.2 and 0.8.4) | BOTH | 1.0.49 | opt |

---

### macabre_animation_entity_guard

**Since:** 1.0.49 · **Target:** Macabre 1.0.0 (same handler in 0.9.2; 0.8.4 also accepted) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MacabreEntityGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_guards49/MacabreEntityGuardMixin.java)

**Macabre animation handler skips plain entities.** Macabre's animation handler runs for every living entity of the world on every tick and tests it against the mod's 122 animated entity classes, all of them GeckoLib entities. For an entity that is not a GeckoLib entity none of those tests can match, so the switch lets the handler return at its own first check; GeckoLib entities run it as before. Nothing else is left out: the tests only read the entity.

**Idea:** Collections Of Optimizations (macabre.skipForeignEntityAnimations), idea text only

With Collections Of Optimizations: COO's macabre.skipForeignEntityAnimations makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 14.82 -> 4.36 ns per non-GeckoLib living entity tick on JDK 21 (JDK 25: 13.85 -> 4.36 ns), no allocation either way; median of interleaved rounds on Core Ultra 9 285K

---

### macabre_item_animation_idle

**Since:** 1.0.49 · **Target:** Macabre 1.0.0 (same class in 0.9.2 and 0.8.4) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MacabreItemAnimationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_guards49/MacabreItemAnimationMixin.java)

**Macabre held-item animation handler stops copying hands.** Twice a tick for every player, Macabre's held-item animation handler copies both held stacks (their tags and capabilities) and only then checks whether it has anything to do: a GeckoLib item in either hand at the start of the tick. The switch makes the same check on the held stacks themselves first and returns when it fails. Exact variant: the two throwaway copies of the held stacks are no longer made (a mod that watches new stacks get their capabilities no longer sees those copies).

**Idea:** Collections Of Optimizations (macabre.skipItemAnimationCopies), idea text only

With Collections Of Optimizations: COO's macabre.skipItemAnimationCopies makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** enchanted sword and shield in hand 438.3 ns and 2,432 B -> 5.8 ns and 0 B per call on JDK 21 (JDK 25: 686.1 ns and 2,912 B -> 5.8 ns), empty hands 8.4 -> 5.5 ns; median of interleaved rounds on Core Ultra 9 285K
