# Oceanic Realms

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Oceanic Realms 1.0.7** (mod id `oceanicrealms`): Oceanic Realms keeps some of its resources encrypted and derives their key from a fixed password and salt. The key is now derived once and kept, instead of again for every encrypted file at every resource reload. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`oceanicrealms_master_key_once`](#oceanicrealms_master_key_once) | Oceanic Realms 1.0.7 | BOTH | 1.1.0 | opt |

---

### oceanicrealms_master_key_once

**Since:** 1.1.0 · **Target:** Oceanic Realms 1.0.7 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`OceanicRealmsKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oceanicrealms_key/OceanicRealmsKeyMixin.java)

**Oceanic Realms: its fixed decryption key is derived once.** Oceanic Realms keeps some of its resources encrypted and derives its decryption key from a fixed password and salt (65,536 rounds of PBKDF2) again for every encrypted file it opens, at every resource reload. With the switch the key is derived the first time and that key is used for every later file. It is the same key every time (fixed password, salt and settings), so every file decrypts the same.

**Idea:** ours

**Measured:** one client session in this pack (about 520 mods, Tectonic terrain, C2ME) on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB) derived the key 249 times as shipped (6.6 s of resource-loading time); with the switch once (21 ms). The run that derived every key compared 248 of them with the kept one and found 0 differences.
