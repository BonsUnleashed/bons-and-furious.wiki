# Better Combat

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Better Combat 1.8.6+1.20.1 (Forge)** (mod id `bettercombat`): the two-handed weapon lookups are skipped on every equipment read that is not the offhand. Since 1.0.49 an item without extra data remembers its weapon attributes until Better Combat's weapon table changes (a datapack load, a server sync), instead of looking the item's id up in the item registry and the weapon table on every equipment read, attack and tooltip. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`bettercombat_offhand_lookup`](#bettercombat_offhand_lookup) | Better Combat 1.8.6+1.20.1-forge | BOTH | 1.0.19 | opt | ~61 → ~6 ns per non-offhand equipment read |
| [`bettercombat_weapon_attributes_memo`](#bettercombat_weapon_attributes_memo) | Better Combat 1.8.6 | BOTH | 1.0.49 | opt | 39.1 → 14.0 ns per held-item lookup, no garbage |

---

### bettercombat_offhand_lookup

**Since:** 1.0.19 · **Script (1.0.19 and earlier):** `furious19-bettercombat-PlayerEntityMixin.js` (exact fingerprint)
**Patched:** `net.bettercombat.mixin.PlayerEntityMixin`, Better Combat's HEAD hook on `Player.getItemBySlot` (Better Combat 1.8.6+1.20.1-forge)
**Mixin (since 1.0.20):** [`OffhandLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bettercombat/OffhandLookupMixin.java)

**What upstream did.** Better Combat hides the offhand item while a two-handed weapon is held. Its hook runs on *every* `Player.getItemBySlot` call, for every slot, and looks up the weapon attributes of both hands first (registry key, map lookup and, for items with NBT, a JSON parse); only then does it check whether the slot is the offhand, the only slot it ever changes.

**What the patch does.** The hook returns at once for every slot other than the offhand. The offhand path is untouched.

**What stays the same.** Every equipment read. In the fixture a player holding a two-handed weapon with a shield in the offhand, and one holding a one-handed weapon, read every slot the same with the switch on and off: the shield still hidden behind the two-handed weapon, still visible behind the one-handed one.

**Measured.** Native full-pack server fixture, 2026-09-28: a non-offhand `getItemBySlot` call took about **6 ns with the switch on and about 61 ns off** (10 million calls each). In the 1.0.19 requalification run (2026-09-29) the non-offhand read took 5.1 ns and the untouched offhand path 47.6 ns. Equipment reads happen on every render and tick path that inspects a player's gear, so this is a small constant saving many times per tick, not a frame-time figure.

---

### bettercombat_weapon_attributes_memo

**Since:** 1.0.49 · **Target:** Better Combat 1.8.6 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ItemWeaponMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bettercombat_c49/ItemWeaponMemoMixin.java), [`WeaponRegistryMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bettercombat_c49/WeaponRegistryMemoMixin.java)

**Better Combat remembers each item's weapon attributes.** Better Combat asks for the weapon attributes of the held items on equipment reads, attacks and tooltips, and every time it looks the item's id up in the item registry and that id in its weapon table. For items without extra data the answer is now remembered on the item itself and used until Better Combat's weapon table changes (a datapack load, a server sync), which clears every remembered answer. Items with extra data are always looked up as before. Every answer is the same object Better Combat would return.

**Idea:** Collections Of Optimizations (bettercombat.cacheWeaponAttributes), idea text only

With Collections Of Optimizations: COO's bettercombat.cacheWeaponAttributes makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Better Combat 1.8.6 (Ryzen 9 3900X): every item with and without extra data, through registrations, re-registrations and two table syncs, and 8 readers while one thread registers: the same object on and off, 15,073 checks; a question for a held item 39.1 -> 14.0 ns, no garbage.
