# AzureLib

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **AzureLib 3.0.13** (mod id `azurelib`), client-side: an animation value that cannot be a number goes to AzureLib's own formula parser without first throwing an exception with a full stack trace. It is the same change as [`molang_number_precheck`](GeckoLib#molang_number_precheck) makes for GeckoLib. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`azurelib_molang_number_precheck`](#azurelib_molang_number_precheck) | AzureLib 3.0.13 | CLIENT | 1.0.45 | opt |

---

### azurelib_molang_number_precheck

**Since:** 1.0.45 · **Target:** AzureLib 3.0.13 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`AzureMolangPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/number_prechecks/AzureMolangPrecheckMixin.java)

**AzureLib Molang numbers without exceptions.** AzureLib carries the same Molang parser as GeckoLib and its two animation caches parse every animation file at each reload (2 of this pack's 3 Molang passes). Same change as molang_number_precheck, on AzureLib's class.

**Idea:** ours (the GeckoLib idea of Collections Of Optimizations applied to AzureLib)

**Measured:** 8,543 -> 7,752 ns per text keyframe value (80 extra frames: 10,153 -> 6,911 ns); 149,143 values identical (Core Ultra 9 285K, JDK 25)
