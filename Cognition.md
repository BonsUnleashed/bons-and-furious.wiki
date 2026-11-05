# Cognition

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Cognition 2.4.12** (mod id `experienceobelisk`): the once-a-second infection step of infected bookshelves and agar blocks remembers what each block would turn into until the recipes or tags change, and your game skips that step, since only the server ever infects. Its tooltip handler leaves other mods' items alone at once instead of building and looking up a description key for every tooltip. One is a trade-off that ships switched off: experience fountains and obelisks find players from the world's player list, so an obelisk serves several players with a linked memory tablet in the order they joined rather than by their positions. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cognition_client_infection_skip`](#cognition_client_infection_skip) | Cognition 2.4.12 | CLIENT | 1.0.49 | opt |
| [`cognition_infecting_recipe_memo`](#cognition_infecting_recipe_memo) | Cognition 2.4.12 | BOTH | 1.0.49 | opt |
| [`cognition_player_scan_lean`](#cognition_player_scan_lean) | Cognition 2.4.12 | BOTH | 1.0.49 | change |
| [`cognition_tooltip_owner_first`](#cognition_tooltip_owner_first) | Cognition 2.4.12 | CLIENT | 1.0.49 | opt |

---

### cognition_client_infection_skip

**Since:** 1.0.49 · **Target:** Cognition 2.4.12 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`InfectAdjacentClientMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cognition_coo49/InfectAdjacentClientMixin.java)

**Cognition: your game skips the bibliophage infection search it can never act on.** Every infected bookshelf and agar block runs its infection step once a second on both sides: it reads its six neighbours and searches the infecting recipes for each, then picks one to infect, but the infection itself only ever happens on the server. With the switch on your game returns at once from that step. Exact variant: your game no longer draws the one random number that step drew (the shared unseeded generator; nothing reproducible depends on it).

**Idea:** Collections Of Optimizations (cognition.skipClientInfection), idea text only

With Collections Of Optimizations: COO's cognition.skipClientInfection makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Cognition's own agar block entity, 60 infecting recipes and six infectable neighbours: 3,653 ns and 4,736 bytes -> 261 ns and 48 bytes per client call (a reflective call in both); 2,000 client calls (1,998 searched the recipes, none wrote) and 2,000 server calls with 476 infections, the same with the switch on (Ryzen 9 3900X).

---

### cognition_infecting_recipe_memo

**Since:** 1.0.49 · **Target:** Cognition 2.4.12 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`InfectingRecipeMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cognition_coo49/InfectingRecipeMemoMixin.java)

**Cognition: the infecting recipe lookup is remembered per block until the recipes or tags change.** Each infection step asks, for every neighbour, which block it would turn into: a new item stack, a copy of the infecting recipe list and a test of every recipe. The answer depends only on the block, so it is kept per block for the current recipe table and reused until the recipes are reloaded, the tags change or Forge resets its ingredient caches. Recipe tables holding a recipe of another class (a mod's subclass could match differently) are always searched as shipped.

**Idea:** Collections Of Optimizations (cognition.cacheInfectingRecipes), idea text only

With Collections Of Optimizations: COO's cognition.cacheInfectingRecipes makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Cognition's own recipe class, 300 infecting recipes: 3,045 ns and 2,596 bytes -> 21 ns and 0.5 bytes per lookup; 18,054 lookups over 1,003 blocks, six recipe tables and tag reloads, the same answers (the same objects) as without the switch; shadow mode 2,006 checks, 0 mismatches (Ryzen 9 3900X).

---

### cognition_tooltip_owner_first

**Since:** 1.0.49 · **Target:** Cognition 2.4.12 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`DescriptionTooltipOwnerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cognition_coo49/DescriptionTooltipOwnerMixin.java)

**Cognition: its description tooltip handler leaves other mods' items alone straight away.** Cognition's tooltip handler runs for every tooltip of every item: it builds the item's description key, looks it up in the language and polls both shift keys before it checks whether the item is one of Cognition's, and adds nothing for any other mod's item. With the switch on it checks the item's mod first and returns at once for other mods' items; Cognition's own items are handled as shipped.

**Idea:** Collections Of Optimizations (cognition.skipForeignTooltipScan), idea text only

With Collections Of Optimizations: COO's cognition.skipForeignTooltipScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline, the skipped string and language lookup per tooltip of another mod's item: 328 ns -> 8 ns (the two shift key polls are skipped too); 1,200 decisions over six mod ids, and a check of Cognition's code that no description is reachable for another mod's item (Ryzen 9 3900X).

---

### cognition_player_scan_lean

**Since:** 1.0.49 · **Target:** Cognition 2.4.12 · **Side:** BOTH · **Kind:** change

**Mixins:** [`FountainPlayerScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cognition_coo49/FountainPlayerScanMixin.java), [`ObeliskPlayerScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cognition_coo49/ObeliskPlayerScanMixin.java)

**Cognition: experience fountains and obelisks find players from the world's player list.** Every bound experience fountain looks for a player standing on it every tick, and every experience obelisk looks for players in its radius once a second, by walking every entity section the box touches. With the switch on both look through the world's player list instead, with the same test the walk makes (players who are not spectators and whose body overlaps the box). Off while Valkyrien Skies is installed: a fountain or obelisk on a ship sits in ship coordinates, where only the walk finds the players standing on the ship.

**Trade-off** (off by default): when two or more players with a linked memory tablet stand around an obelisk, it serves them in the order they joined the server instead of the order of their positions, so a different player may get his experience back first.

**Idea:** Collections Of Optimizations (cognition.leanPlayerScan), idea text only

With Collections Of Optimizations: COO's cognition.leanPlayerScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the game's own level and entity sections, 4 players and 300 other mobs: 136 ns and 188 bytes -> 26 ns and 52 bytes per fountain search; 4,000 searches found the same players (63 of 142 multi-player answers in another order) (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
