# The Immersive Music Mod

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **The Immersive Music Mod 1.1.0** (mod id `timm`): its 147 songs are streamed like Minecraft's own music instead of being decoded whole and kept in sound memory, so that memory no longer grows with every song heard and a song starts after its first second is decoded. Its debug messages are logged at DEBUG level, so they no longer fill the console and the main log, and the once-a-second structure check around each player is left out while the structure playlist is empty (1.1.0 never loads it). One is a gameplay fix that ships switched off: creative mode plays the current biome's playlist first, as survival does. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`timm_creative_biome_playlist`](#timm_creative_biome_playlist) | The Immersive Music Mod 1.1.0 | CLIENT | 1.0.49 | change |
| [`timm_debug_log_level`](#timm_debug_log_level) | The Immersive Music Mod 1.1.0 | BOTH | 1.0.49 | fix |
| [`timm_stream_music`](#timm_stream_music) | The Immersive Music Mod 1.1.0 | CLIENT | 1.0.49 | fix |
| [`timm_structure_scan_idle_skip`](#timm_structure_scan_idle_skip) | The Immersive Music Mod 1.1.0 | SERVER | 1.0.49 | opt |

---

### timm_debug_log_level

**Since:** 1.0.49 · **Target:** The Immersive Music Mod 1.1.0 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`TimmDebugLevelMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/timm_c49/TimmDebugLevelMixin.java)

**The Immersive Music Mod: its debug messages go to the debug log instead of the console and latest.log.** The mod writes its debug messages at INFO level, always: 20 lines a second ("Current biome not registered in playlist") while a song plays in a biome without a playlist, and a line per structure near each player every second ("Structure distance was not registered"). With this switch the same messages go to the same logger at DEBUG level. Fix: the console and logs/latest.log no longer fill up with them; logs/debug.log still has every line.

**Idea:** Collections Of Optimizations (timm.debugLogToDebug), idea text only

With Collections Of Optimizations: COO's timm.debugLogToDebug makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on TIMM's own debugLog, 3,000 random messages: every one went to the same logger with the same text at DEBUG instead of INFO (Core Ultra 9 285K)

---

### timm_stream_music

**Since:** 1.0.49 · **Target:** The Immersive Music Mod 1.1.0 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`TimmSoundStreamMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/timm_c49/TimmSoundStreamMixin.java)

**The Immersive Music Mod: songs are streamed like Minecraft's own music instead of being kept whole in sound memory.** The mod's 147 songs are not marked for streaming, so Minecraft decodes each song whole before it starts and keeps the decoded sound (tens of megabytes per song) in sound memory until the next resource reload: every song you have heard stays there. With this switch the mod's songs (its "music/" sounds) play through the streaming path Minecraft uses for its own music: the same sound, decoded a second at a time, nothing kept after the song ends. Fix: sound memory no longer grows with every new song, and a song starts after its first second is decoded.

**Idea:** Collections Of Optimizations (timm.streamMusic), idea text only

With Collections Of Optimizations: COO's timm.streamMusic makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** TIMM's 147 songs give the same samples streamed a second at a time as decoded whole (3,907 MB of sound data in all, 25.4 MB for the middle song, 57.1 MB the largest); a song can start after 1.6 ms of decoding instead of 180.5 ms (445 ms for the longest); 3,000 random sounds: only TIMM's songs changed; the stream question asked per sound played still takes 0.31 ns, decided once when the sounds are loaded (Core Ultra 9 285K)

---

### timm_structure_scan_idle_skip

**Since:** 1.0.49 · **Target:** The Immersive Music Mod 1.1.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`TimmStructureIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/timm_c49/TimmStructureIdleMixin.java)

**The Immersive Music Mod: the once-a-second structure check around each player is left out while it has no structure.** Once a second per player the mod looks up every structure in the 25 chunks around the player to find structure music, but version 1.1.0 never loads its structure playlist, so every lookup ends with a log line and nothing else. With this switch the check stops before the lookups while the playlist is empty, and runs as before as soon as it has an entry. Exact variant: what is left out is the lookups themselves: their log lines and, for a player whose nearby chunks are not loaded yet, the early load of those chunks; no song, packet or saved data changes.

**Idea:** Collections Of Optimizations (timm.skipStructureScan), idea text only

With Collections Of Optimizations: COO's timm.skipStructureScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the once-a-second check for a player while the playlist is empty 6,991 -> 24 ns and 19,945 -> 24 bytes; with an entry in the playlist the lookups run as before (7,512 -> 6,291 ns); 3,000 random checks gave the same results apart from the lookups left out (Core Ultra 9 285K)

---

### timm_creative_biome_playlist

**Since:** 1.0.49 · **Target:** The Immersive Music Mod 1.1.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`TimmCreativeBiomeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/timm_c49/TimmCreativeBiomeMixin.java)

**The Immersive Music Mod: creative mode plays the current biome's playlist, as survival does.** In creative mode the mod plays its small creative playlist and fades those songs out when you walk into a biome whose playlist lacks a song you heard earlier in survival. With this switch creative mode picks from the current biome's playlist first, exactly as survival does, and uses the creative playlist only in biomes without one.

**Gameplay fix** (off by default): creative mode plays biome songs (fading them on biome changes as survival does), and a creative-playlist song no longer fades out because of an earlier survival song.

**Idea:** Collections Of Optimizations (timm.creativeBiomeMusic), idea text only

With Collections Of Optimizations: COO's timm.creativeBiomeMusic makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on TIMM's own creative music choice, 3,000 random biome and playlist setups: the biome's songs where its playlist has some (1,470 setups changed), the creative playlist elsewhere; the fade of a creative song because of an earlier survival song (1,106 setups without the switch) no longer happens (Core Ultra 9 285K)

**Ships switched off.** Set the key to `true` to use it.
