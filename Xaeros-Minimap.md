# Xaero's Minimap

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Xaero's Minimap 26.6.0** (mod id `xaerominimap`), all client-side and all trade-offs that ship switched off: the radar lists are not rebuilt while the minimap is hidden, their rebuild runs right after the frame instead of inside the client tick, the minimap picture is redrawn at most a set number of times per second (60 by default), and an element pass that drew nothing waits for the next client tick. The trades: other mods see empty radar lists while the minimap is hidden, radar dots move one frame later on frames that run a tick, the picture changes at most that many times per second, and a waypoint or dot coming into view can appear up to 50 ms later. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`xaerominimap_empty_element_renderer_skip`](#xaerominimap_empty_element_renderer_skip) | Xaero's Minimap 26.6.0 | CLIENT | 1.0.49 | change |
| [`xaerominimap_hidden_radar_skip`](#xaerominimap_hidden_radar_skip) | Xaero's Minimap 26.6.0 | CLIENT | 1.0.49 | change |
| [`xaerominimap_map_redraw_cap`](#xaerominimap_map_redraw_cap) | Xaero's Minimap 26.6.0 | CLIENT | 1.0.49 | change |
| [`xaerominimap_radar_after_frame`](#xaerominimap_radar_after_frame) | Xaero's Minimap 26.6.0 | CLIENT | 1.0.49 | change |

---

### xaerominimap_hidden_radar_skip

**Since:** 1.0.49 · **Target:** Xaero's Minimap 26.6.0 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`MmHiddenRadarTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmHiddenRadarTickMixin.java), [`MmMinimapDrawnMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmMinimapDrawnMixin.java), [`MmHiddenFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmHiddenFrameMixin.java)

**Xaero's Minimap: no radar list rebuild while the minimap is hidden.** Xaero's Minimap sorts every loaded entity into its radar categories on every client tick, also while the minimap is hidden (F1, toggled off, no minimap item). With this switch that rebuild is left out while no screen is open and the minimap was not drawn in the last frame; the radar lists are emptied when it stops, and the first time the minimap is drawn again they are rebuilt before it draws.

**Trade-off** (off by default): while the minimap is hidden its radar lists are empty, which only other mods reading them can notice; the first frame it is drawn again shows the entities where they are in that frame instead of at the tick.

**Idea:** Collections Of Optimizations (xaerominimap.skipHiddenRadar), idea text only

With Collections Of Optimizations: COO's xaerominimap.skipHiddenRadar makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real MinimapProcessor.onClientTick (3,000 scripted frames with 0 to 3 client ticks, the minimap shown or hidden, screens, world changes): 936 radar rebuilds instead of 1,385 (558 left out while hidden, 109 run at the first draw), every step as documented, with the switch's flag off call for call as shipped; 5.3 ns per tick to decide (Core Ultra 9 285K); the time a rebuild takes (0.2-4 ms per tick near many entities) is measured in the game only

**Ships switched off.** Set the key to `true` to use it.

---

### xaerominimap_radar_after_frame

**Since:** 1.0.49 · **Target:** Xaero's Minimap 26.6.0 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`MmRadarDeferTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmRadarDeferTickMixin.java), [`MmRadarAfterFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmRadarAfterFrameMixin.java)

**Xaero's Minimap: the radar lists are rebuilt right after the frame.** Xaero's Minimap rebuilds its radar lists inside the client tick, which makes the frame that runs a tick slower near many entities. With this switch the rebuild runs once right after that frame is shown (before the frame rate limit's wait).

**Trade-off** (off by default): on the frame that runs a client tick the radar dots are those of the tick before, so they move one frame later.

**Idea:** Collections Of Optimizations (xaerominimap.deferRadarUpdate), idea text only

With Collections Of Optimizations: COO's xaerominimap.deferRadarUpdate makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (same script): 1,165 radar rebuilds instead of 1,385, one after each frame that ran client ticks with that frame's last tick values, none lost when the world went away (7 dropped with it), every step as documented; the frame time it moves is measured in the game only

**Ships switched off.** Set the key to `true` to use it.

---

### xaerominimap_map_redraw_cap

**Since:** 1.0.49 · **Target:** Xaero's Minimap 26.6.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`MmRedrawCapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmRedrawCapMixin.java)

**Xaero's Minimap: the minimap picture is redrawn at most a set number of times per second.** Xaero's Minimap redraws its whole picture (map chunks, grid, rotation, radar dots, waypoints) on every frame. With this switch it is redrawn at most the value times per second and the last picture is shown in between; a change of size, shape, zoom, cave level, dimension or the loaded map area redraws it at once.

**Trade-off** (off by default): the minimap picture, its turning and the dots on it change at most the value times per second, which can look less smooth at high frame rates.

**Value:** minimap redraws per second, default 60, range 1-1000

**Idea:** Collections Of Optimizations (xaerominimap.renderFpsCap), idea text only

With Collections Of Optimizations: COO's xaerominimap.renderFpsCap makes the same change. That option is a number of redraws per second whose default, 0, is off, so Bons and Furious counts any value as off: while this switch is on it applies and leaves COO's copy out; while it is off, COO's copy runs as COO is set. One log line says which.

**Measured:** offline: at 240 frames per second 58 redraws in one second at 60 and 20 at 20, never two closer than 1/value second; a change of framebuffer, size, zoom, view, shape, cave level or north lock redraws at once; 28.2 ns per frame to decide (Core Ultra 9 285K). Frame times at 60 and with the switch off: from the in-game check (pending)

**Ships switched off.** Set the key to `true` to use it.

---

### xaerominimap_empty_element_renderer_skip

**Since:** 1.0.49 · **Target:** Xaero's Minimap 26.6.0 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`MmElementSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmElementSkipMixin.java), [`MmElementTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/xaerominimap_c49/MmElementTickMixin.java)

**Xaero's Minimap: an element pass that drew nothing waits for the next client tick.** Every frame Xaero's Minimap walks all waypoints (in the world and on the minimap), radar entities and tracked players to draw them, even when none is in view. With this switch a pass of Xaero's own that drew nothing on the first frame of a client tick leaves its walk out on the other frames of that tick; passes of other mods always run.

**Trade-off** (off by default): a waypoint or dot that comes into view between two client ticks appears up to 50 ms later.

**Idea:** Collections Of Optimizations (xaerominimap.skipEmptyElementRenderers), idea text only

With Collections Of Optimizations: COO's xaerominimap.skipEmptyElementRenderers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline: 8,000 renderer runs (400 ticks of 4 frames, Xaero's four renderers and one of another mod): 3,525 element walks left out, every decision as documented, the other mod's renderer never; 3.5 ns per renderer and frame to decide (Core Ultra 9 285K); the walk it saves (10-90 us per frame with 20-100 waypoints out of view) is measured in the game only

**Ships switched off.** Set the key to `true` to use it.
