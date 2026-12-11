# Goblins Tyranny

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Goblins Tyranny 1.2.3-forge-1.20.1** (mod id `goblins_tyranny`): its animation dispatcher returns early for entities that are not its own, and the disguise check keeps its tag key instead of building one on every call. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`goblins_animation_entity_guard`](#goblins_animation_entity_guard) | Goblins Tyranny 1.2.3 | BOTH | 1.0.14 | opt | −64.1 % unrelated tick |
| [`goblins_cached_disguise_tag`](#goblins_cached_disguise_tag) | Goblins Tyranny 1.2.3 | BOTH | 1.0.14 | opt | −93.5 %, 176 → 0 B |

---

### goblins_animation_entity_guard

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-goblin_animation.js`
**Patched:** `goblinstyranny.init.EntityAnimationFactory.onEntityTick`
**Mixin (since 1.0.20):** [`GoblinsAnimationGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator/GoblinsAnimationGuardMixin.java)

The same narrowly qualified non-`GeoEntity` fast return as Terramity's, applied to Goblins Tyranny's dispatcher (28 type branches; all 28 target classes verified to implement `GeoEntity`). Same preservation rules; same restricted-license packaging.

**Measured.** Unrelated entity tick **102.27 → 36.68 ns (−64.1 %)**, 0 B both.

**Since 1.1.2.** Goblins Tyranny 1.2.5b and newer no longer have the animation dispatcher this control guards, so on those builds this control stands down with one `INFO` line (`fixed upstream in goblins_tyranny 1.2.5b, stands down`). On older builds it works as before.

---

### goblins_cached_disguise_tag

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-disguise.js`
**Patched:** `goblinstyranny.procedures.IsDisguisedProcedure.execute(Event, Entity)`
**Mixin (since 1.0.20):** [`GoblinsDisguiseTagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator/GoblinsDisguiseTagMixin.java)

**What upstream did.** On every non-null living-entity tick the procedure constructed `ResourceLocation("goblins_tyranny:goblins")` and called `TagKey.create`, which builds a candidate `TagKey` and probes the interner, to test a constant tag.

**What the patch does.** Creates the `TagKey` once (deferred to the first eligible execution) and keeps the `EntityType.is(tag)` call on every execution. It does **not** cache whether an entity belongs to the tag, so data-pack tag reloads remain effective. Null guard and disguise/target logic keep their order.

**Measured.** Disguise tag lookup **125.63 → 8.13 ns (−93.5 %), 176 → 0 B**.

**Since 1.1.2.** Goblins Tyranny 1.2.5b and newer build their disguise tag key once themselves, so on those builds this control stands down with one `INFO` line (`fixed upstream in goblins_tyranny 1.2.5b, stands down`). On older builds it works as before.
