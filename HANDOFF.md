# Handoff — RedHEN 14.04 Chain Updates

**Audience:** next engineer / AI taking over this workspace  
**Workspace:** `C:\Users\iDntUseModz\Desktop\RedTEAM_1404_Lab` — PS4 browser chain (redcore kernel stage, RedTEAM / RedHEN layout)  
**Last edit date:** 2026-12-10  
**Supported firmwares:** PS4 14.04 primary (14.02 also present)

---

## CRITICAL NOTE FIRST — test status & honesty

**None of these edits have been executed on a real 14.04 console yet.** No
live 14.04 hardware was available during this pass. Everything documented here
comes from static inspection, offline binary/dump checks, and `node --check` on
modified JavaScript files. `BUILD_1404.md` notes that 14.04 has **not** yet been
tested on hardware.

**Do NOT claim this build is "working" or "verified bug-free" until all three
checks pass:**

1. Booting the chain on a physical 14.04 PS4,
2. Seeing the hook monitor report `2/2 hook points active on 14.04`, and
3. Installing/launching a `.pkg` to verify fPKG functionality in practice.

Before those three pass, state the status accurately as **"statically verified;
live 14.04 console run pending."**

---

## Summary of edits & rationale

### 1. `redcore.js` — hook signature bytes (false-positive fix)

The hook monitor inspects kernel call sites 4 seconds after the HEN thread starts
to verify whether `e8` (relative `CALL`) hooks were actually written. It compares
live bytes against stored **original** bytes to distinguish untouched code from
active hooks.

The original 5-byte sequence for `hook2` contained an **arithmetic mistake**:

| FW | Previous (incorrect) | Updated (corrected) |
|---|---|---|
| 14.02 | `e8 41 34 fe ff` | `e8 41 36 f8 ff` |
| 14.04 | `e8 41 36 fe ff` | `e8 41 36 f8 ff` |

Formula check (`rel32 = target − (site + 5)`):

- 14.04 hook2: `0x6276b0 − (0x6a406a + 5) = −0x7c9bf` → `41 36 f8 ff`
- 14.02 hook2: `0x627270 − (0x6a3c2a + 5) = −0x7c9bf` → `41 36 f8 ff`

**Impact:** because the stored baseline bytes were wrong, an unpatched call site
failed the "original" match and got flagged as `HOOKED` even when nothing had
changed. Both firmwares now use the corrected bytes:

```js
const RED_HOOK_TARGETS = {
  "14.02": [
    { rva: 0x06a39f9, orig: [0xe8, 0x72, 0x38, 0xf8, 0xff], label: "mountpfs_hook1" },
    { rva: 0x06a3c2a, orig: [0xe8, 0x41, 0x36, 0xf8, 0xff], label: "mountpfs_hook2" },
  ],
  "14.04": [
    { rva: 0x6a3e39, orig: [0xe8, 0x72, 0x38, 0xf8, 0xff], label: "mountpfs_hook1" },
    { rva: 0x6a406a, orig: [0xe8, 0x41, 0x36, 0xf8, 0xff], label: "mountpfs_hook2" },
  ],
};
