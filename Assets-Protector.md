# Assets Protector

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Assets Protector 1.0.0** (mod id `aes`), a library that lets mods ship encrypted resources and reads every resource the game opens: a resource whose end only looks like its encrypted tail, with a length its cipher cannot decrypt, is refused before the slow key derivation, with the same result as before, and its text pattern is compiled once instead of for every resource. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`assetsprotector_undecryptable_skip`](#assetsprotector_undecryptable_skip) | Assets Protector 1.0.0 | BOTH | 1.1.0 | opt |

---

### assetsprotector_undecryptable_skip

**Since:** 1.1.0 · **Target:** Assets Protector 1.0.0 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`AssetsProtectorPatternMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/assetsprotector_decrypt/AssetsProtectorPatternMixin.java), [`AssetsProtectorPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/assetsprotector_decrypt/AssetsProtectorPrecheckMixin.java)

**Assets Protector: no key derivation for files it cannot decrypt.** Assets Protector (a library for encrypted mod resources) reads every resource the game opens. When the end of a file looks like its encrypted tail, it derives a key (65,536 rounds of PBKDF2, slow while the game is still starting) and then tries to decrypt. Files of other mods match by chance: in this pack 30 of 389,209 resources, none of them encrypted. Their tails have a length its cipher cannot decrypt, so every attempt fails after the key derivation and Assets Protector hands out the file as it was. It also compiles the same text pattern again for every resource. With the switch a tail of such a length is refused before the key derivation, with the same exception, and the pattern is compiled once. Every resource comes out the same.

**Idea:** ours

**Measured:** starting a new world on the dedicated server on an otherwise idle Ryzen 9 3900X (12 cores, 32 GB): launch to ready 103.0 s with the switch and 103.7 s without. On an otherwise idle Core Ultra 9 285K (24 cores, 64 GB), a run that let every refused call run as shipped compared 10 calls on the server (1.25 s of key derivation) and 20 in a client session (0.69 s), and every one of them ended with the same exception; the pattern was compiled once instead of 135,319 times on the server and 274,256 times in the client session.
