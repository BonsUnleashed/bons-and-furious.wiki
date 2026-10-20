# Species

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Species 3.5** (mod id `species`), a client-side fix: a mob disguised with a Wicked Mask no longer crashes the game when another mod draws it ridden or carried. Alex's Caves, Alex's Mobs, Cataclysm, Legendary Monsters, Primal and Unusual Prehistory draw mobs that way. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`species_post_disguise_guard`](#species_post_disguise_guard) | Species 3.5 | CLIENT | 1.0.45 | fix |

---

### species_post_disguise_guard

**Since:** 1.0.45 · **Target:** Species 3.5 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`ForgeClientEventsPostGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/species_post_guard/ForgeClientEventsPostGuardMixin.java)

**no crash when a disguised Species mob is ridden or carried.** Species draws the disguise of anything wearing a Wicked Mask with a stored mob by cancelling its render event. Its listener hears both halves of that event, and the second half cannot be cancelled: normally that half never reaches the disguise code, but Alex's Caves, Alex's Mobs, Cataclysm, Legendary Monsters, Primal and Unusual Prehistory send it themselves when they draw a ridden or held mob, and the game then crashed ("Rendering entity in world"). The disguise code now runs only for the first half; everything else is unchanged.

**Idea:** Collections Of Optimizations (species.fixDoubleRenderListener), idea text only; this narrower variant is ours

With Collections Of Optimizations (tested 5.1, client): its option species.fixDoubleRenderListener fixes the same render listener. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** on the real class over 144 event combinations: the 4 crash combinations throw before and behave like an unmasked mob after, the other 140 are identical; 3.0 ns per call either way (Core Ultra 9 285K).
