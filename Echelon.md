# Echelon

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Echelon 1.2.6 (Linggango Variant)** (mod id `tiered`): each time the game asks a tiered item for its attribute modifiers (tooltips on every frame, equipment changes, other mods' checks), Echelon builds every tier modifier's id with a fresh MD5 hash; the switch keeps the ids it has made in a small table and hands the same ids out again. The modifiers are identical, only the hashing is skipped. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`echelon_tier_uuid_memo`](#echelon_tier_uuid_memo) | Echelon - Linggango Variant 1.2.6 | BOTH | 1.0.49 | opt |

---

### echelon_tier_uuid_memo

**Since:** 1.0.49 · **Target:** Echelon - Linggango Variant 1.2.6 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TierUuidMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/echelon_coo49/TierUuidMemoMixin.java)

**Echelon derives each tier modifier's id once instead of on every attribute query.** Every time the game asks a tiered item for its attribute modifiers (tooltips every frame for each slot, equipment changes, other mods' checks), Echelon builds each tier modifier's id from its attribute, slot and the item's tier id with a fresh MD5 hash. The switch keeps the id it got for the same text in a small fixed table and hands the same id out again; the ids are identical, only the hashing is skipped.

**Idea:** Collections Of Optimizations (echelon.cacheTierAttributeUuids), idea text only

With Collections Of Optimizations: COO's echelon.cacheTierAttributeUuids makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Echelon's real handler, 20,000 attribute queries: identical modifiers; against the unmodified handler class (as Echelon ships it, in its own class loader) per query of a sword with six tier entries: 2,431.1 -> 1,165.0 ns, 2,450.2 -> 2,307.7 ns when every id is new, an untiered sword the same (per-round median ratio 1.08; Ryzen 9 3900X).
