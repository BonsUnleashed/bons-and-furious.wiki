# Industrial Foregoing

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Industrial Foregoing 3.5.22** (mod id `industrialforegoing`): the Stasis Chamber check it makes on every tick of every mob reads the mob's Forge data only where it exists, instead of creating an empty ForgeData tag that every mob then keeps in memory and in its save. The answers are the same, and mobs that nothing else stores Forge data on no longer carry that empty tag. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`industrialforegoing_stasis_filter_peek`](#industrialforegoing_stasis_filter_peek) | Industrial Foregoing 3.5.22 | BOTH | 1.0.49 | opt |

---

### industrialforegoing_stasis_filter_peek

**Since:** 1.0.49 · **Target:** Industrial Foregoing 3.5.22 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PpStasisEntityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/persistentpeek_coo49/PpStasisEntityMixin.java), [`PpStasisFilterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/persistentpeek_coo49/PpStasisFilterMixin.java)

**Industrial Foregoing: the Stasis Chamber check no longer creates empty mob data.** On every tick of every mob, Industrial Foregoing asks the mob's Forge data whether a Stasis Chamber holds it. Asking creates that data the first time, so every mob gets an empty Forge data tag that it keeps in memory and saves with itself. With the switch the check reads the mob's data when it exists and otherwise answers from a shared empty tag that nothing writes; a mob class with its own data method is still asked through that method. Exact variant: mobs that nothing stores Forge data on no longer carry and save an empty ForgeData tag.

**Idea:** Collections Of Optimizations (industrialforegoing.skipStasisTagChurn), idea text only

With Collections Of Optimizations: COO's industrialforegoing.skipStasisTagChurn makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Industrial Foregoing's own filter and Mob Grinding Utils' chicken checks (Ryzen 9 3900X): 24,000 twin cases on each side (no data, empty data, the Stasis key, other keys, a class with its own data method) gave the same answers and the same data as Industrial Foregoing's own class, and 1,809 (server) / 1,629 (client) empty data tags were not made; against that class the check of a mob 5.22 -> 1.65, 5.20 -> 1.60 and 5.12 -> 1.61 ns in three separate runs (16 interleaved rounds each, median; two identical arms 0.996 and 0.999), its first check 65.9 -> 1.9 bytes.
