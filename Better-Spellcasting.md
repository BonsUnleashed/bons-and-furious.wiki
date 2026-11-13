# Better Spellcasting

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Better Spellcasting 1.2.0** (mod id `better_spellcasting`), both gameplay fixes that ship switched off: a weapon's on-hit spell, armed by a swing, is cast only when the hurt that uses it comes within a set time after that swing (40 ticks by default), not on whatever you hurt next, minutes or even a relog later. Your game also stops sending an extra swing message when you hit a creature, a message that could move the weapon's spell combo on a second time, or move it on for a hit the server refused. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`better_spellcasting_queued_spell_expiry`](#better_spellcasting_queued_spell_expiry) | Better Spellcasting 1.2.0 | SERVER | 1.0.49 | change |
| [`better_spellcasting_server_swing_only`](#better_spellcasting_server_swing_only) | Better Spellcasting 1.2.0 | CLIENT | 1.0.49 | change |

---

### better_spellcasting_queued_spell_expiry

**Since:** 1.0.49 · **Target:** Better Spellcasting 1.2.0 · **Side:** SERVER · **Kind:** change

**Mixins:** [`BscComboStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/betterspellcasting_coo49/BscComboStateAccessor.java), [`BscQueuedSpellExpiryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/betterspellcasting_coo49/BscQueuedSpellExpiryMixin.java)

**Better Spellcasting: a weapon's on-hit spell fires only on a hit soon after the swing that armed it.**

**Gameplay fix** (off by default): Better Spellcasting arms a weapon's on-hit spell when you swing and casts it the next time anything you cause hurts a creature: an arrow, fire, another weapon, minutes or even a relog later, because an armed spell is never cleared. With this on, the armed spell is still used up by that hurt, but it is cast only when the swing that armed it was at most the value's ticks before; an older one, or one armed in a world played earlier in the same session (its clock differs), is dropped without casting. Swings and combos work as before. None of Better Spellcasting's code is copied.

**Value:** ticks an armed on-hit spell waits for its hit, default 40 (COO's default), range 1-1200

**Idea:** Collections Of Optimizations (betterspellcasting.expireQueuedSpell, betterspellcasting.queuedSpellWindow), idea text only

With Collections Of Optimizations: COO's betterspellcasting.expireQueuedSpell makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: 900 random sequences of swings and hurts (relogs, other attackers, hurts on the client, worlds whose clock starts again) at 40 and at 5: switch off = Better Spellcasting's own casts; on = the same casts except the ones whose swing was older than the value (3,366 of 5,085 at 40, 1,656 of 2,512 at 5), at the boundary too

**Ships switched off.** Set the key to `true` to use it.

---

### better_spellcasting_server_swing_only

**Since:** 1.0.49 · **Target:** Better Spellcasting 1.2.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`BscSwingPacketMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/betterspellcasting_coo49/BscSwingPacketMixin.java)

**Better Spellcasting: your game no longer sends an extra swing message when you hit a creature.**

**Gameplay fix** (off by default): when you hit a creature, Better Spellcasting's server counts the hit itself and your game also sends it a swing message. The server ignores that message only when both arrive on the same tick, so a message that arrives a tick late moves your weapon's spell combo on a second time, and a hit the server refused (out of reach, cancelled) still moves it on and can cast the weapon's on-attack spell. With this on your game sends no swing message for hits on creatures (the server's own count stays); swings at the air still send theirs, the only way the server learns of them. None of Better Spellcasting's code is copied.

**Idea:** Collections Of Optimizations (betterspellcasting.skipRedundantSwingPacket), idea text only

With Collections Of Optimizations: COO's betterspellcasting.skipRedundantSwingPacket makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: the client handlers in all four cases (hits and air swings, client and server levels): only the message of a hit on a creature is left out; 300 random hit sequences through the server's swing code: with the messages the combo moved on 713 extra times (439 late messages, 291 refused hits), without them exactly once per accepted hit

**Ships switched off.** Set the key to `true` to use it.
