# Tome of Blood: Rebirth

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Tome of Blood: Rebirth 0.4.5** (mod id `tomeofblood`): a Mimic augment with nothing in front of it no longer reads outside the spell's part list and throws, which took the server tick or the client down; it now applies only its own modifiers. The living mage armour keeps each Blood Magic living upgrade's modifier id instead of hashing it again (an MD5 digest) every time the armour is asked for its attributes, and the leftover template line `HELLO from server starting` is no longer logged at every server start. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`tomeofblood_living_upgrade_uuid_memo`](#tomeofblood_living_upgrade_uuid_memo) | Tome of Blood: Rebirth 0.4.5 | BOTH | 1.0.49 | opt |
| [`tomeofblood_mimic_index_guard`](#tomeofblood_mimic_index_guard) | Tome of Blood: Rebirth 0.4.5 | BOTH | 1.0.49 | fix |
| [`tomeofblood_server_start_log_silence`](#tomeofblood_server_start_log_silence) | Tome of Blood: Rebirth 0.4.5 | SERVER | 1.0.49 | fix |

---

### tomeofblood_living_upgrade_uuid_memo

**Since:** 1.0.49 · **Target:** Tome of Blood: Rebirth 0.4.5 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TobLivingUpgradeUuidMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tomeofblood_coo49/TobLivingUpgradeUuidMixin.java)

**Tome of Blood: living mage armour upgrade ids computed once per upgrade.** Tome of Blood's living mage armour hands every trained Blood Magic living upgrade its attribute modifiers each time anything asks the armour for its attributes (armour and stack changes, tooltips, recipe viewers), with a modifier id hashed from the upgrade's name (an MD5 digest per upgrade per call). An upgrade name seen before now gets the id the original computed for it (at most 4,096 names are kept); new names are hashed as before. Exact variant: an upgrade's id is the same object on every call instead of a new equal one; every id is equal to before.

**Idea:** Collections Of Optimizations (tomeofblood.cacheLivingUpgradeUuids), idea text only

With Collections Of Optimizations: COO's tomeofblood.cacheLivingUpgradeUuids makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tome of Blood: Rebirth 0.4.5: 5,049 upgrade names, 15,147 calls, every id equal to the original's; per trained upgrade of one chestplate's attribute request 231.9 -> 70.6 ns, 417 -> 121 bytes allocated (Ryzen 9 3900X)

---

### tomeofblood_mimic_index_guard

**Since:** 1.0.49 · **Target:** Tome of Blood: Rebirth 0.4.5 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`TobMimicIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tomeofblood_coo49/TobMimicIndexMixin.java)

**Tome of Blood: a Mimic augment with nothing in front no longer breaks the spell.** The Mimic augment copies the augment in front of the spell part it modifies. When nothing stands in front (the part being resolved is the first of the spell), the stock code reads the part list outside its bounds and throws an IndexOutOfBoundsException out of the spell, which takes the server tick or the client down with it. Fix: a read outside the part list counts as "no augment in front": Mimic then applies only its own modifiers, as it does when the part in front is not an augment. Every spell with a real part in front of Mimic is unchanged.

**Idea:** Collections Of Optimizations (tomeofblood.fixMimicAugmentIndex), idea text only

With Collections Of Optimizations: COO's tomeofblood.fixMimicAugmentIndex makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tome of Blood: Rebirth 0.4.5: 61 spells, 424 index cases: the 180 in range unchanged (86 of them applied the augment in front), all 244 stock IndexOutOfBoundsException cases reproduced and answered with Mimic's own modifiers; the in-range path against the class as shipped: stock 9.91 -> ours 9.89 ns, ratio 1.000, A/A spread 0.991-1.009 (a no-op augment in front: 9.89 -> 9.86 ns, ratio 1.005) (Ryzen 9 3900X, idle)

---

### tomeofblood_server_start_log_silence

**Since:** 1.0.49 · **Target:** Tome of Blood: Rebirth 0.4.5 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`TobServerStartLogMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tomeofblood_coo49/TobServerStartLogMixin.java)

**Tome of Blood: no template line at server start.** Tome of Blood still carries its mod template's example server start handler, which writes "HELLO from server starting" to the log at every server start and every single player world load. Fix: that one template line is no longer written; any other message is logged as before.

**Idea:** Collections Of Optimizations (tomeofblood.silenceServerStartLog), idea text only

With Collections Of Optimizations: COO's tomeofblood.silenceServerStartLog makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Tome of Blood: Rebirth 0.4.5: three server starts each way: off writes the line once per start, on writes nothing; both return normally
