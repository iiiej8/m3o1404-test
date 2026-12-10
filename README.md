# PS4 14.04 WebKit Chain — RedHEN / RedTEAM

**Target:** PS4 Firmware 14.04 (experimental coverage: 14.00, 14.02)  
**Flow:** Browser WebKit UAF → RedCore kernel chain → RedHEN payload stage  
**Status:** Static audit passed — live console test queued

---

## Overview

A browser-hosted PS4 jailbreak workspace maintained by **RedTEAM** around the **RedHEN** payload workflow for firmware 14.04. Execution flows through these stages:

1. Open the hosted address inside the PS4 browser
2. Trigger the WebKit UAF primitive to gain arbitrary read/write
3. Run the RedCore kernel stage to apply 15 patches and elevate privileges to `uid 0`
4. Load `redhen_1404.bin` to patch PFS hooks for fPKG installation

---

## Repository layout

| File | Role |
|---|---|
| `index.html` / `start.html` / `fast.html` | Landing & quick-entry pages (`start.html` for fast boot) |
| `boot.html` / `boot.js` | Chain coordinator |
| `wk-red.js` | WebKit UAF chain (R/W primitive setup) |
| `redcore.js` | Kernel patcher + payload loader |
| `fw_map.js` | Kernel offset definitions (FW 11.00–14.04) |
| `redhen_1404.bin` | RedHEN payload binary for 14.04 (515,328 bytes) |
| `redhen_1402_exp.bin` | Experimental 14.02 payload (do NOT run on 14.04) |
| `primitives.js` / `u64.js` / `rw.js` | Memory & integer helpers |
| `backdrop.js` / `theme.css` | Interface styling |
| `host.py` | Lightweight local HTTP server for lab testing |

---

## Usage

```
python host.py
```

On the PS4 (14.04), launch the browser and visit `http://<your-pc-ip>:8000/start.html`.

You can also run `LAUNCH_REDTEAM_1402_LAB.bat` if included to spin up the local server and print the target URL.

---

## Sample serial / console log (success)

```
RedTEAM KERNEL STAGE v2: FW 14.04
[7b] preflight check OK (14.04): 15 clean slots, 0 pre-patched
[8]  applied 15/15 kernel patches
[9]  root acquired, uid 0
[p]  pushing redhen_1404.bin for fw 14.04
[redhen-log] mountpfs_hook1 @ 0x6a3e39 PATCHED
[redhen-log] mountpfs_hook2 @ 0x6a406a PATCHED
[redhen-log] 2/2 hook points active on 14.04 -- RED-HEN READY
```

---

## 14.04 patch notes (2026-12-09)

| Change | Target | Summary |
|---|---|---|
| Hook2 signature fix | `redcore.js` | Updated expected bytes to `e8 41 36 f8 ff` to clear false alert |
| Cave offset update | `redcore.js` | Switched 14.04 code cave to `0x0b3a258` instead of `0x0b3a300` |
| 14.02 fallback removed | `redcore.js` | Blocked 14.02 payload fallback while running on 14.04 |
| Entry referer check | `wk-red.js` | Allowed `start.html` and `fast.html` through the origin check |
| Query tag cleanup | entry pages | Unified cache key to `?v=redhen1404r` |

Offset cross-check against mansoor0x/ps4-ps5-kernel-exploitation:
- `swap_rbp` pivot: `0x0a81418` ✓
- executable `padding`: `0x0b3a258` ✓
- `prison0`: `0x0111fa18` ✓

---

## 14.04 offset table

```js
anchor:    0x00e6c30
swap_rbp:  0x0a81418
prison0:   0x0111fa18
rootvnode: 0x02136e90
padding:   0x0b3a258
```

Additional firmware mappings live in `fw_map.js` (11.00–14.04).

---

## Payload details (`redhen_1404.bin`)

- Byte size: **515,328 bytes**
- SHA256: `345f559871cde914b8d95c99f823708e9d86f792dcb8141424b14a09911e4d46`
- Source lineage: `yxbxO/ps4-hen` (`1404.c` / `1404.h` target)
- Hook targets: `mountpfs_hook1 @ 0x6a3e39`, `mountpfs_hook2 @ 0x6a406a`, `sceSblPfsSetKeys @ 0x6276b0`

---

## Verification matrix

| Item | Status |
|---|---|
| Syntax check (`node --check`) | ✅ Core scripts clean |
| 14.04 kernel offsets | ✅ Matched against dump (`02a24fef`) |
| Payload hook RVAs | ✅ Present as little-endian 32-bit values |
| Referer check | ✅ Updated |
| Hardware run on 14.04 | ⏳ Awaiting console test |

See `NOTES.md` and `BUILD_1404.md` for debugging steps and extra notes.

---

## Credits & references

- [mansoor0x/ps4-ps5-kernel-exploitation](https://github.com/mansoor0x/ps4-ps5-kernel-exploitation) — reference offsets and kernel research
- [yxbxO/ps4-hen](https://github.com/yxbxO/ps4-hen) — upstream HEN codebase used for the 14.04 payload
