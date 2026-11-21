# Enigmatic Legacy

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Enigmatic Legacy 2.30.1** (mod id `enigmaticlegacy`): an idle Heart of the Guardian searches only for guardians instead of every monster around its bearer, creative tabs find Enigmatic Legacy's items from the first walk over the item registry instead of walking every item of every mod each time, and each player's list of angered guardians drops guardians that were killed or discarded. The Ring of the Seven Curses skips its visibility check for mobs it cannot anger (it acts only on piglins and neutral mobs) while no other mod listens to or changes that check. A second version that skips it in any case is a trade-off that ships switched off: other mods' visibility listeners and hooks then no longer see the ring's checks, though the ring itself acts as before. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`enigmaticlegacy_angered_guardians_prune`](#enigmaticlegacy_angered_guardians_prune) | Enigmatic Legacy 2.30.1 | SERVER | 1.0.49 | fix |
| [`enigmaticlegacy_creative_tab_members_memo`](#enigmaticlegacy_creative_tab_members_memo) | Enigmatic Legacy 2.30.1 | BOTH | 1.0.49 | opt |
| [`enigmaticlegacy_cursed_ring_anger_candidates`](#enigmaticlegacy_cursed_ring_anger_candidates) | Enigmatic Legacy 2.30.1 | SERVER | 1.0.49 | change |
| [`enigmaticlegacy_cursed_ring_anger_candidates_exact`](#enigmaticlegacy_cursed_ring_anger_candidates_exact) | Enigmatic Legacy 2.30.1 | SERVER | 1.0.49 | opt |
| [`enigmaticlegacy_guardian_heart_idle_gate`](#enigmaticlegacy_guardian_heart_idle_gate) | Enigmatic Legacy 2.30.1 | SERVER | 1.0.49 | opt |

---

### enigmaticlegacy_angered_guardians_prune

**Since:** 1.0.49 · **Target:** Enigmatic Legacy 2.30.1 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`ElGuardianPruneMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticlegacy_coo49/ElGuardianPruneMixin.java)

**Enigmatic Legacy: the angered guardians list forgets killed guardians.** Enigmatic Legacy remembers, for every player, each guardian that ever took that player as its target, and never takes one out: guardians killed or discarded long ago stay in the list for the rest of the session, and the list is searched again whenever a guardian picks a new target. Fix: right before the handler adds a guardian, the guardians in the list that were killed or discarded are removed. Such an entity never comes back, so every answer the list gives about a living guardian stays the same.

**Idea:** Collections Of Optimizations (enigmaticlegacy.pruneAngeredGuardians), idea text only

With Collections Of Optimizations: COO's enigmaticlegacy.pruneAngeredGuardians makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler with random guardians, players and removals (killed, discarded, unloaded, changed dimension): 1,385 additions and 4,010 list answers identical with and without the switch, 213 destroyed guardians pruned; in the first trial the stock list held 74 entries, 16 of them dead guardians, the switched one 58.

---

### enigmaticlegacy_creative_tab_members_memo

**Since:** 1.0.49 · **Target:** Enigmatic Legacy 2.30.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ElCreativeTabMembersMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticlegacy_coo49/ElCreativeTabMembersMixin.java)

**Enigmatic Legacy: creative tabs find its items without walking every item.** Whenever a creative tab is filled, Enigmatic Legacy walks the whole item registry (every item of every mod) to find its own tab members. With the switch the members found on the first walk are kept with their registry ids, in registry order, and later tabs use them while the registry holds as many items and every kept member still has its id (a remap, as on joining a server, makes it walk again). Every member is asked the same questions in the same order.

**Idea:** Collections Of Optimizations (enigmaticlegacy.groupCreativeTabMembers), idea text only

With Collections Of Optimizations: COO's enigmaticlegacy.groupCreativeTabMembers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler and a real Forge registry: 2,400 tab events between random remaps, new items, dropped and blocked ids: 142,287 member calls identical with and without the switch (the kept list reused 1,601 times, walked again 799 times); a tab event with 30,000 items and 300 members 293.7 us and 483,020 B -> 5.22 us and 228 B (Ryzen 9 3900X, interleaved medians).

---

### enigmaticlegacy_guardian_heart_idle_gate

**Since:** 1.0.49 · **Target:** Enigmatic Legacy 2.30.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`ElGuardianHeartGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticlegacy_coo49/ElGuardianHeartGateMixin.java)

**Enigmatic Legacy: an idle Heart of the Guardian searches only guardians.** Every Heart of the Guardian in a player's inventory searches all monsters around the player on every tick. The list serves the heart's ability only when the bearer is cursed, the heart sits in the hotbar and is not cooling down; otherwise only a loop over it runs, and that loop acts on guardians without a target and nothing else. With the switch the monster search is made only when the ability can run; otherwise the loop gets the guardians of the same box from a guardian search (the same guardians in the same order), which walks nothing while the world holds no guardian at all.

**Idea:** Collections Of Optimizations (enigmaticlegacy.guardianHeartScanInterval), idea text only

With Collections Of Optimizations: COO's enigmaticlegacy.guardianHeartScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real inventory tick with the real entity sections: 3,000 random worlds (cursed or not, hotbar, cooldown, up to 11 guardians, elder and busy guardians) gave the same targets, attackers, effects, sounds, cooldown and entity search count with and without the switch; an idle heart among 300 monsters 6,246 ns and 4,808 B -> 397 ns and 248 B with no guardian in the world, 6,753 -> 1,210 ns with six busy guardians around (Ryzen 9 3900X, interleaved medians).

---

### enigmaticlegacy_cursed_ring_anger_candidates

**Since:** 1.0.49 · **Target:** Enigmatic Legacy 2.30.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`ElCursedRingCandidatesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticlegacy_coo49/ElCursedRingCandidatesMixin.java)

**Enigmatic Legacy: the Ring of the Seven Curses asks visibility only of mobs it can anger.** For every living entity around a player wearing the ring, every tick, the ring first asks how visible the player is to it (Minecraft's checks plus a Forge visibility event to every listener) and only then tests whether it is a piglin or a neutral mob, the only ones it acts on. With the switch that question is left out for all other entities.

**Trade-off** (off by default): visibility event listeners and mods that hook the player's visibility no longer see these questions from the ring; the ring itself acts exactly as before.

**Idea:** Collections Of Optimizations (enigmaticlegacy.narrowCursedRingAngerScan), idea text only

With Collections Of Optimizations: COO's enigmaticlegacy.narrowCursedRingAngerScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real ring tick with 200 mobs in range that are neither piglins nor neutral mobs: 13,562 ns and 14,906 B -> 8,298 ns and 5,306 B (Ryzen 9 3900X, interleaved medians; offline the visibility event reaches no listener, which in a pack it does).

**Ships switched off.** Set the key to `true` to use it.

---

### enigmaticlegacy_cursed_ring_anger_candidates_exact

**Since:** 1.0.49 · **Target:** Enigmatic Legacy 2.30.1 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`ElCursedRingExactMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticlegacy_coo49/ElCursedRingExactMixin.java), [`ElVisibilityLookMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticlegacy_coo49/ElVisibilityLookMixin.java), [`ElVisibilityHooksLookMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/enigmaticlegacy_coo49/ElVisibilityHooksLookMixin.java)

**Enigmatic Legacy: the Ring of the Seven Curses skips unused visibility checks while nothing listens.** The question that enigmaticlegacy_cursed_ring_anger_candidates leaves out, left out only while that changes nothing: no listener of Forge's visibility event is registered, the player's visibility method and Forge's visibility hook are Minecraft's and Forge's own code (checked on the loaded classes: no other mod's code merged into them), and the player's class keeps Minecraft's method. The left-out call then only computed a number nobody reads.

**Idea:** Collections Of Optimizations (enigmaticlegacy.narrowCursedRingAngerScan), idea text only

With Collections Of Optimizations: COO's enigmaticlegacy.narrowCursedRingAngerScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real ring: the skipped passes proven on the ring's bytecode to only read and continue, the check of the merged classes, and 768 decisions over both switches, listeners, player classes and entity kinds all as expected; the ring tick with 200 such mobs in range 13,562 ns and 14,906 B -> 9,386 ns and 5,306 B (Ryzen 9 3900X, interleaved medians).
