# Citadel

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 171-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Citadel 2.6.1** (mod id `citadel`), both client-side: model boxes are drawn without creating new vectors for every vertex, and since 1.0.36 Citadel's arm-pose event is built only when a listener can act on it. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`citadel_model_vertices`](#citadel_model_vertices) | Citadel 2.6.1 | CLIENT | 1.0.28 | opt |
| [`citadel_pose_hand_events`](#citadel_pose_hand_events) | Citadel 2.6.1 with Alex's Caves 2.0.2 and Alex's Mobs 1.22.9 | CLIENT | 1.0.36 | opt |

---

### citadel_model_vertices

**Since:** 1.0.28 · **Target:** Citadel 2.6.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CitadelBoxVerticesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/citadel/CitadelBoxVerticesMixin.java)

**Citadel model boxes without new vectors per vertex.** Citadel draws its model boxes (Alex's Mobs, Alex's Caves, Ice and Fire and many more) with a new vector for every quad's normal and every vertex's position. In a full pack the JIT does not remove them: the review-8 profile had 90 MB of these vectors in 90 seconds, 1.2% of the render thread's time. On the render thread both now come from one reused vector set to the same values, and the same matrix math runs on it, so every vertex written is the one Citadel writes. Other threads allocate as before.

**Measured:** 11,744 -> 800 B per 12-box model render on real classes (5% less time in the bench); 7,480 checks of models compared byte for byte.

---

### citadel_pose_hand_events

**Since:** 1.0.36 · **Target:** Citadel 2.6.1 with Alex's Caves 2.0.2 and Alex's Mobs 1.22.9 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CitadelPoseHandSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/CitadelPoseHandSkipMixin.java)

**Citadel's arm-pose event only when a listener can act.** Citadel builds and posts its own arm-pose event twice per humanoid model per frame. Its listeners in the pack act only for Alex's Caves' shield, gauntlet, spear, raygun, shot gum and candy-cane items, its Subterranodon, nuclear bomb and gum worm rides and the Sugar Rush effect, and for a used Vine Lasso. While the bus holds only those two listeners and none of these applies, the event is not built. Off in packs without both Alex's mods (their listeners are fingerprinted).

**Idea:** ours (extends Collections Of Optimizations' Cataclysm idea to Citadel's event)

**Measured:** Alex's Caves' listener alone was 0.16% of the render thread (an earlier profile of this pack); together with the Cataclysm switch 132.3 ns, 176 B -> 67.7 ns, 48 B per pair; shadow 22,642 checks, 0 mismatches (Core Ultra 9 285K).
