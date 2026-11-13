# XaeroLib

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **XaeroLib 1.7.3 (in Xaero's Minimap 26.6.0 and Xaero's World Map 1.47.0)** (mod id `xaerolib`), both client-side: every config read of Xaero's Minimap and World Map (100 to 250 per frame) reuses the current config profile found last, and on servers with XaeroLib and in single player also the "ignore enforcement if you may edit" answer, until something in XaeroLib's config changes or, for that answer, a world is loaded or left. Every answer is the one XaeroLib would give; the second switch relies on the first and stands aside while it is off. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`xaerolib_current_profile_memo`](#xaerolib_current_profile_memo) | XaeroLib 1.7.3 (in Xaero's Minimap 26.6.0 and Xaero's World Map 1.47.0) | CLIENT | 1.0.49 | opt |
| [`xaerolib_enforcement_read_memo`](#xaerolib_enforcement_read_memo) | XaeroLib 1.7.3 (in Xaero's Minimap 26.6.0 and Xaero's World Map 1.47.0) | CLIENT | 1.0.49 | opt |

---

### xaerolib_current_profile_memo

**Since:** 1.0.49 · **Target:** XaeroLib 1.7.3 (in Xaero's Minimap 26.6.0 and Xaero's World Map 1.47.0) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`XlCurrentProfileMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerolib_c49/XlCurrentProfileMemoMixin.java), [`XlConfigTrackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerolib_c49/XlConfigTrackMixin.java), [`XlManagersTrackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerolib_c49/XlManagersTrackMixin.java), [`XlProfilesTrackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerolib_c49/XlProfilesTrackMixin.java), [`XlRedirectorTrackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerolib_c49/XlRedirectorTrackMixin.java), [`XlClientRedirectorTrackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerolib_c49/XlClientRedirectorTrackMixin.java)

**XaeroLib: the current config profile is looked up again only after a config change.** Every config read of Xaero's Minimap and World Map (100 to 250 per frame) first looks up the current config profile: the current-profile setting, the profile list and a compare with the profile found last time. With this switch the profile found last is kept and used again until anything in XaeroLib's config changes (a setting, a profile added or removed, a config loaded, a redirect registered), which is counted at the change itself, so the answer is always the one XaeroLib would give. Settings with a redirect on the current-profile setting keep XaeroLib's lookup.

**Idea:** Collections Of Optimizations (xaerolib.cacheConfigProfile), idea text only

With Collections Of Optimizations: COO's xaerolib.cacheConfigProfile makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a config read 19.1 -> 11.9 ns, one with a redirect 37.0 -> 19.4 ns, a config change 21.2 -> 21.6 ns (two runs without the switch differ as much); 45,000 random config reads, changes, profile changes, redirects and world changes gave the same answers and errors (Ryzen 9 3900X)

---

### xaerolib_enforcement_read_memo

**Since:** 1.0.49 · **Target:** XaeroLib 1.7.3 (in Xaero's Minimap 26.6.0 and Xaero's World Map 1.47.0) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`XlEnforcementMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerolib_c49/XlEnforcementMemoMixin.java)

**XaeroLib: the "ignore server enforcement" setting is read again only after a config change.** On any server with XaeroLib (and in singleplayer) every config read of Xaero's mods also reads one more setting through the whole lookup chain, "ignore enforcement if you may edit", to decide whether the server's enforced values apply. With this switch that answer is kept per profile and used again until anything in XaeroLib's config changes or a world is loaded or left; the outer tests (player present, enforced profile set) still run every time. It uses the change counting of xaerolib_current_profile_memo and stands aside while that switch is off.

**Idea:** Collections Of Optimizations (xaerolib.cacheEnforcementCheck), idea text only

With Collections Of Optimizations: COO's xaerolib.cacheEnforcementCheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a config read on a server with enforcement 25.9 -> 14.0 ns with both switches; the same 45,000-step check gave the same answers and errors (Ryzen 9 3900X)
