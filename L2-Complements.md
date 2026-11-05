# L2 Complements

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **L2 Complements 2.6.1** (mod id `l2complements`): on every damage attempt against a living entity, its immunity checks test the kind of damage before they look for up to seven immunity enchantments on the target's equipment, and the same attacks are blocked. Maximum durability lookups compare enchantment id texts instead of parsing every id on the item, tooltips without its enchantment description lines are left alone at once, and the set of chain-digging players becomes safe to read from the client thread while the server thread changes it (single player and LAN hosts). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`l2complements_attack_checks_cheap_first`](#l2complements_attack_checks_cheap_first) | L2 Complements 2.6.1 | BOTH | 1.0.49 | opt |
| [`l2complements_breaker_set_concurrent`](#l2complements_breaker_set_concurrent) | L2 Complements 2.6.1 | BOTH | 1.0.49 | fix |
| [`l2complements_enchant_id_string_compare`](#l2complements_enchant_id_string_compare) | L2 Complements 2.6.1 | BOTH | 1.0.49 | opt |
| [`l2complements_tooltip_line_precheck`](#l2complements_tooltip_line_precheck) | L2 Complements 2.6.1 | CLIENT | 1.0.49 | opt |

---

### l2complements_attack_checks_cheap_first

**Since:** 1.0.49 · **Target:** L2 Complements 2.6.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`AttackFeatureChecksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2complements_coo49/AttackFeatureChecksMixin.java), [`EntityFeatureListAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2complements_coo49/EntityFeatureListAccess.java), [`EntityFeatureAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2complements_coo49/EntityFeatureAddMixin.java)

**L2 Complements: attack immunity checks test the damage type before the equipment.** On every damage attempt against any living entity (every hit, every burning or poison tick) L2 Complements looks up up to seven immunity enchantments on the target's equipment, and only afterwards checks whether the damage is of the matching kind (projectile, fire, explosion, magic, no attacker, a pet attacking its owner). The switch checks the damage first and looks up the enchantment only when the damage matches; once another mod has extended one of these checks, every check runs as shipped. The same attacks are blocked as before.

**Idea:** Collections Of Optimizations (l2complements.leanAttackChecks), idea text only

With Collections Of Optimizations: COO's l2complements.leanAttackChecks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Ryzen 9 3900X, Ryzen 9 3900X): 40,000 random attacks (every mix of damage tags, no, plain and tamed attackers, enchanted armour, the config gate both ways, another mod's check on a feature) give the same cancellations, owner lookups and third-party checks. Against L2 Complements' unmodified handler (stock; 12 interleaved rounds, median, event object included): a mob's hit on a target without equipment 164 -> 36 ns, in 4 enchanted armour pieces 6,226 -> 941 ns and 8,992 -> 1,376 bytes, a burn tick 193 -> 117 ns; with another mod's check on every feature 0.998 to 1.075 of stock (three runs)

---

### l2complements_breaker_set_concurrent

**Since:** 1.0.49 · **Target:** L2 Complements 2.6.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`BreakerSetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2complements_coo49/BreakerSetMixin.java)

**L2 Complements: the chain-digging player set is safe to read from the client thread.** L2 Complements keeps the players that are chain-digging right now in a plain set that the server thread changes while the client thread reads it to hide block-break particles; in single player and on a LAN host both threads use the same set. Fix: the set becomes a copy-on-write set, so a read during a change always gets a correct answer; nothing else changes.

**Idea:** Collections Of Optimizations (l2complements.fixBreakerSetRace), idea text only

With Collections Of Optimizations: COO's l2complements.fixBreakerSetRace makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Ryzen 9 3900X, Ryzen 9 3900X): a thread asking for a player that is in the set while another thread grows it: 4,372 wrong answers in 1.08 million reads with the shipped set, none in 59.7 million with the new one (L2 Complements' real class: 6 wrong answers shipped, none with the fix); 20,000 random dig programs answer the same. Against the unmodified class (stock; 12 interleaved rounds, median): the per-block check 3.9 -> 0.6 ns, 6.7 -> 0.8 ns during a dig, one chain dig's enter and leave 18.7 -> 16.3 ns

---

### l2complements_enchant_id_string_compare

**Since:** 1.0.49 · **Target:** L2 Complements 2.6.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EnchantIdLevelMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2complements_coo49/EnchantIdLevelMixin.java)

**L2 Complements: durability enchantment lookup compares ids without parsing them.** Every time the game asks an enchanted item for its maximum durability (each durability bar drawn, each damage taken) L2 Complements turns every enchantment id on the item into a new resource location to find its own enchantment. The switch compares the id texts directly, with the same rules (the bare and ":" forms of minecraft ids included), so the answer is the same without building anything.

**Idea:** Collections Of Optimizations (l2complements.leanEnchantmentLookup), idea text only

With Collections Of Optimizations: COO's l2complements.leanEnchantmentLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Ryzen 9 3900X, Ryzen 9 3900X): 400,000 generated ids match the game's own id parsing exactly and 60,000 random enchantment lists give the same level. Against the unmodified class (stock; 12 interleaved rounds, median): one enchantment, another one asked for 114 -> 52 ns, 4 with the one asked for first 136 -> 76 ns, last 401 -> 136 ns and 632 -> 0 bytes, 8 without it 756 -> 219 ns and 1,256 -> 0 bytes

---

### l2complements_tooltip_line_precheck

**Since:** 1.0.49 · **Target:** L2 Complements 2.6.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`TooltipLinePrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2complements_coo49/TooltipLinePrecheckMixin.java)

**L2 Complements: tooltips without its description lines are left alone at once.** For every tooltip of an enchanted item or book (every frame it is shown, every recipe viewer panel) L2 Complements reads the item's enchantments and copies every line before it looks for its own enchantment description lines. The switch looks at the lines first and returns at once when none of them can be one of those; tooltips look exactly as before.

**Idea:** Collections Of Optimizations (l2complements.skipUnrelatedTooltips), idea text only

With Collections Of Optimizations: COO's l2complements.skipUnrelatedTooltips makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Ryzen 9 3900X, Ryzen 9 3900X): 30,000 random tooltips (its description lines direct and wrapped, other keys, enchanted books, unknown ids) end with the same lines and the same errors. Against the unmodified handler (stock; 12 interleaved rounds, median): an enchanted sword's 8-line tooltip without such lines 671 -> 49 ns and 848 -> 0 bytes, an unenchanted item 3.5 -> 3.5 ns; a tooltip that has such a line (the handler then runs as shipped) 0.977 to 1.134 of stock in five runs, within the noise between two stock copies
