# Transmog

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Transmog forge-1.3.0+1.20** (mod id `transmog`), client-side: a transmogged item that is drawn or shows its tooltip finds its appearance by the stored appearance tag itself instead of hashing the whole stored appearance again each time (three times per drawn item, for every armour slot of every drawn player and mob). It is a trade-off that ships switched off: a look is remembered for the item's stored data, so if a mod changes that data in place on your client the earlier look shows until the item is replaced, and two looks that share a hash can show each other's look. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`transmog_appearance_cache_identity`](#transmog_appearance_cache_identity) | Transmog forge-1.3.0+1.20 | CLIENT | 1.0.49 | change |

---

### transmog_appearance_cache_identity

**Since:** 1.0.49 · **Target:** Transmog forge-1.3.0+1.20 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`TransmogAppearanceCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/transmog_coo49/TransmogAppearanceCacheMixin.java)

**Transmog: drawn appearances are found by their stored tag, not by hashing it.** Every time a transmogged item is drawn (three times per drawn item, for every armour slot of every drawn player and mob) or its tooltip is shown, Transmog turns the stored appearance back into an item, looking it up in one cache shared by the render thread and the integrated server, keyed by a hash it recomputes over the whole stored appearance each time. On the client the appearance is now found by the stored appearance tag itself, in small tables of its own, and only a tag not seen before is hashed (and looked up by that hash, as before).

**Trade-off** (off by default): an item's transmog look is remembered for that item's stored data. If a mod changes that data in place on your client, the earlier look shows until the item is replaced (Transmog itself always stores new data, and items sent by the server arrive as new data), and two different looks that happen to share a hash can show the other look of the pair. The transmog table on the server works as before.

**Idea:** Collections Of Optimizations (transmog.identityAppearanceCache), idea text only

With Collections Of Optimizations: COO's transmog.identityAppearanceCache makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Transmog's own code (Ryzen 9 3900X), against the switch off: 20,000 lookups on 300 stacks gave the same appearance as shipped (the one pair of tags sharing a hash showed one of its two looks in each arm), the server thread kept the mod's cache, two threads at once got every answer right; an enchanted, named appearance drawn again 168.7 -> 19.0 ns and 32 -> 0 B per lookup, a new copy drawn once 225.9 -> 143.8 ns, a new copy asked once 400.3 -> 399.4 ns, untransmogged items and the server thread unchanged (7.7 ns; 167.7 -> 167.3 ns).

**Ships switched off.** Set the key to `true` to use it.
