# Create Crafts & Additions

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Create Crafts & Additions 1.20.1-1.3.3** (mod id `createaddition`), both client-side gameplay fixes that ship switched off: the hum of its electric machines keeps playing instead of being ended and started again every quarter second, because Create's "enable ambient sounds" setting is read the way Create reads it. Its machine-sound bookkeeping runs once per client tick, at the end as Create's does, so a second check in the same tick no longer ends a hum whose machines reported earlier in that quarter second. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`createaddition_ambient_sound_toggle_fix`](#createaddition_ambient_sound_toggle_fix) | Create Crafts & Additions 1.20.1-1.3.3 | CLIENT | 1.0.49 | change |
| [`createaddition_soundscape_end_phase`](#createaddition_soundscape_end_phase) | Create Crafts & Additions 1.20.1-1.3.3 | CLIENT | 1.0.49 | change |

---

### createaddition_ambient_sound_toggle_fix

**Since:** 1.0.49 · **Target:** Create Crafts & Additions 1.20.1-1.3.3 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`CASoundScapesToggleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/createaddition_c49/CASoundScapesToggleMixin.java)

**Create Crafts & Additions machine hum keeps playing instead of restarting.** Create Crafts & Additions plays one looping hum per group of nearby electric machines and checks every quarter second which loops to end. It reads Create's "enable ambient sounds" setting the wrong way round for that check, so with ambient sounds on (the default) it ends every loop every quarter second and the next machine report starts it again.

**Gameplay fix** (off by default): the setting is read as Create reads it: a loop keeps playing while its machines report and ends at the next check after they stop; with ambient sounds off every loop ends at the next check.

**Idea:** Collections Of Optimizations (createaddition.fixAmbientSoundToggle), idea text only

With Collections Of Optimizations: COO's createaddition.fixAmbientSoundToggle makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** four machine groups humming for one minute: stock starts 1,920 loops and ends 1,916, with the fix 4 loops play the whole minute and none ends

**Ships switched off.** Set the key to `true` to use it.

---

### createaddition_soundscape_end_phase

**Since:** 1.0.49 · **Target:** Create Crafts & Additions 1.20.1-1.3.3 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`ClientEventHandlerEndPhaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/createaddition_c49/ClientEventHandlerEndPhaseMixin.java)

**Create Crafts & Additions ticks its machine sounds once per client tick.** Create Crafts & Additions runs its machine-sound bookkeeping at the start and again at the end of every client tick (Create runs its own only at the end), so its quarter-second loop check can run twice in one tick, and the second run ends a loop whose machines reported earlier in that quarter second but not in that very tick.

**Gameplay fix** (off by default): the bookkeeping runs once per client tick, at the end, as Create's does.

**Idea:** Collections Of Optimizations (createaddition.soundscapeTickOnce), idea text only

With Collections Of Optimizations: COO's createaddition.soundscapeTickOnce makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the sound bookkeeping of one client tick with 8 loops 57.7 -> 24.8 ns; Ryzen 9 3900X, median of 9 alternating JVM rounds

**Ships switched off.** Set the key to `true` to use it.
