# Cosmetic Armor Reworked

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **CosmeticArmorReworked 1.20.1-v1a** (mod id `cosmeticarmorreworked`), client-side: the queue it uses to put a player's real armor back after drawing the cosmetic armor is kept in a field on the player, instead of being looked up in a cache two to four times per drawn player per frame. Each player still has one queue for as long as the player exists. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cosmeticarmor_restore_queue_field`](#cosmeticarmor_restore_queue_field) | Cosmetic Armor Reworked 1.20.1-v1a | CLIENT | 1.0.49 | opt |

---

### cosmeticarmor_restore_queue_field

**Since:** 1.0.49 · **Target:** Cosmetic Armor Reworked 1.20.1-v1a · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`PlayerRestoreQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cosmeticarmor_coo49/PlayerRestoreQueueMixin.java), [`RenderHandlerCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cosmeticarmor_coo49/RenderHandlerCacheMixin.java)

**Cosmetic Armor Reworked keeps each player's armor restore queue on the player.** Cosmetic Armor Reworked swaps the cosmetic armor in before a player is drawn and puts the real armor back afterwards, from a queue it looks up per player in a weak-key cache: two to four cache lookups per drawn player per frame, plus the first-person hand and arm. The switch keeps that same queue in a field on the player, created on first use as the cache creates it, so each lookup is a field read. One queue per player for as long as the player exists, as before.

**Idea:** Collections Of Optimizations (cosmeticarmor.perPlayerRestoreQueue), idea text only

With Collections Of Optimizations: COO's cosmeticarmor.perPlayerRestoreQueue makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes, 180,000 random render events of 1-4 players: the same armour on every player after every event and one queue per player; against the unmodified PlayerRenderHandler (the class as Cosmetic Armor ships it, in its own class loader): a player's pre + post render pair 75.9 -> 39.9 ns, a first-person hand render 77.6 -> 40.6 ns (Ryzen 9 3900X; per-round median ratios 1.90 and 1.91).
