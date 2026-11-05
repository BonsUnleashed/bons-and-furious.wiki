# FancyMenu

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **FancyMenu 3.9.14** (mod id `fancymenu`), all client-side: on the render thread its render state lives in a plain field instead of three thread-local lookups per pose change. Since 1.0.49 the screenshot that its seamless world loading takes every second is read back in the background instead of stalling a frame, and open screens are identified without repeating its blacklist, identifier and class lookups several times a frame. Two are trade-offs that ship switched off: it checks the internet connection once per interval (600 seconds by default) instead of every 20 seconds, so a lost or restored connection is noticed later, and local file paths that passed its check against links outside the game folder are remembered until FancyMenu reloads, so a file swapped for such a link during the session is not dropped at once. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`fancymenu_internet_probe_interval`](#fancymenu_internet_probe_interval) | FancyMenu 3.9.14 | CLIENT | 1.0.49 | change |
| [`fancymenu_local_source_memo`](#fancymenu_local_source_memo) | FancyMenu 3.9.14 | CLIENT | 1.0.49 | change |
| [`fancymenu_render_thread_state`](#fancymenu_render_thread_state) | FancyMenu 3.9.14 | CLIENT | 1.0.28 | opt |
| [`fancymenu_screen_identity_memo`](#fancymenu_screen_identity_memo) | FancyMenu 3.9.14 | CLIENT | 1.0.49 | opt |
| [`fancymenu_seamless_capture_async`](#fancymenu_seamless_capture_async) | FancyMenu 3.9.14 | CLIENT | 1.0.49 | opt |

---

### fancymenu_render_thread_state

**Since:** 1.0.28 · **Target:** FancyMenu 3.9.14 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`FancyMenuStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu/FancyMenuStateMixin.java)

**FancyMenu render state kept in a field on the render thread.** FancyMenu tracks the current scale, translation and rotation of every PoseStack through three ThreadLocals, updated on every push, pop, scale, translate and rotate of every model part, block entity, item and HUD element: thousands of ThreadLocal lookups per frame, nearly all on the render thread. On the render thread the value now lives in a plain field that takes over what the thread's ThreadLocal held; every other thread keeps the ordinary ThreadLocal. Every thread sees exactly the values and objects it saw before. Read once at start.

**Measured:** 26.8 -> 16.8 ns per push, translate and pop on the render thread with 200 other ThreadLocals live; 412,008 checks identical.

---

### fancymenu_seamless_capture_async

**Since:** 1.0.49 · **Target:** FancyMenu 3.9.14 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`SeamlessCaptureMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_capture_c49/SeamlessCaptureMixin.java), [`NativeImagePixelsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_capture_c49/NativeImagePixelsMixin.java)

**FancyMenu's seamless-loading screenshots without a frame stall.** With FancyMenu's "seamless world loading" option on, FancyMenu takes a screenshot of the game every second to use as the next loading-screen background: the render thread waits for the GPU, copies the whole screen back and fixes every pixel, a hitch every second. The screenshot is now read back in the background from the same point of the same frame, so the saved background is byte for byte the one FancyMenu saves. It stands aside when another mod hooks the screenshot. Exact variant: each screenshot is ready a few frames after it is taken instead of at once (leaving the world finishes a pending one first).

**Idea:** Collections Of Optimizations (fancymenu.seamlessCaptureInterval), idea text only

With Collections Of Optimizations: COO's fancymenu.seamlessCaptureInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** render-thread time per screenshot 3.95 -> 0.63 ms at 1920 x 1080 and 19.33 -> 2.41 ms at 3840 x 2160 (without the wait for the GPU's queued frame, which stock adds in game); FancyMenu's calls between screenshots unchanged (68.4 ns); Ryzen 9 3900X with an RTX 3080, median of 7 alternating JVM rounds

---

### fancymenu_internet_probe_interval

**Since:** 1.0.49 · **Target:** FancyMenu 3.9.14 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`WebUtilsProbeIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_files_c49/WebUtilsProbeIntervalMixin.java)

**FancyMenu checks the internet connection less often.** For the whole session FancyMenu sends a web request to google.com every 20 seconds, to know whether the internet is available to layouts that show web content or depend on a connection. With this switch it checks once at start and then once per chosen interval.

**Trade-off** (off by default): FancyMenu notices a lost or restored internet connection up to that interval late instead of within 20 seconds, so menu layouts that depend on the connection switch later.

**Value:** seconds between checks, default 600 (COO's default), range 20-86400

**Idea:** Collections Of Optimizations (fancymenu.internetProbeSeconds), idea text only

With Collections Of Optimizations: COO's fancymenu.internetProbeSeconds makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** with the bundled 600 seconds 7 web requests per hour instead of 181 (the first one still at start; 120 seconds gives 31).

**Ships switched off.** Set the key to `true` to use it.

---

### fancymenu_local_source_memo

**Since:** 1.0.49 · **Target:** FancyMenu 3.9.14 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`LocalSourceMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_files_c49/LocalSourceMemoMixin.java), [`ReloadEpochMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_files_c49/ReloadEpochMixin.java)

**FancyMenu resolves each local file path once.** Each time a menu layout is built, FancyMenu checks every local file it uses (images, texts, JSON, videos) against the disk twice to make sure no link leads outside the game folder, which can stall menu opening on Windows with antivirus scanning. A path that passed this check is now remembered until FancyMenu reloads; files are still only read after FancyMenu's own check right before reading.

**Trade-off** (off by default): if a layout's local file or folder is replaced during the session by a link that points outside the game folder, the menu keeps treating that source as found (an image already loaded from it may keep showing) until FancyMenu reloads, instead of dropping it at the next menu opening.

**Idea:** Collections Of Optimizations (fancymenu.memoLocalSources), idea text only

With Collections Of Optimizations: COO's fancymenu.memoLocalSources makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** checking a layout's local image 571 -> 0.006 us once remembered (a background image in config/fancymenu/assets 699 -> 0.006 us; Windows, median of 9 rounds).

**Ships switched off.** Set the key to `true` to use it.

---

### fancymenu_screen_identity_memo

**Since:** 1.0.49 · **Target:** FancyMenu 3.9.14 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`ScreenBlacklistMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_identity_c49/ScreenBlacklistMemoMixin.java), [`UniversalIdentifierIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_identity_c49/UniversalIdentifierIndexMixin.java), [`IdentifierClassMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fancymenu_identity_c49/IdentifierClassMemoMixin.java)

**FancyMenu identifies screens without repeating its lookups.** While a menu or container screen is open, FancyMenu works out several times a frame which screen it is: it runs its blacklist rules over the screen's class name, walks its whole list of universal screen identifiers and asks the class loader whether the screen class exists. The answers that cannot change are now kept: what FancyMenu's own blacklist rules say about each class name (rules other mods added are still asked every time, in the same order, as before; any added rule drops what was kept), an index of the identifier list (built again a few lookups after an identifier is registered) and the classes already found. Every answer is the same as before.

**Idea:** Collections Of Optimizations (fancymenu.cacheScreenBlacklist, fancymenu.cacheScreenIdentifiers), idea text only

With Collections Of Optimizations: COO's fancymenu.cacheScreenBlacklist, fancymenu.cacheScreenIdentifiers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a blacklist check 172 -> 8 ns (181 -> 16 ns with another mod's rule present), a universal identifier lookup 281 -> 18 ns (2,338 -> 2,335 ns right after a new identifier was registered), a screen class check 849 -> 18 ns (a missing class 36.2 -> 35.3 us), the best identifier for a screen 1,228 -> 35 ns.
