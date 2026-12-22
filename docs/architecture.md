# Architecture

This document expands on the chain summary in the root
[`README.md`](../README.md). It describes the release bundle as it is served
to a PS5 Pro on retail firmware 14.20.

## Components

| Component | Role |
| --- | --- |
| `host.py` | Answers DNS for `manuals.playstation.net` with the host PC IP, serves the bundle over HTTPS on TCP 443, and accepts `/beacon/*` progress posts. |
| `index.html` | The page loaded through the PS5 **Settings → User's Guide** route. It loads `src/main.js`. |
| `src/main.js`, `src/core.js`, `src/userland.js` | Runtime bootstrap, firmware gate, and native helper plumbing. `main.js` refuses firmware other than 14.20. |
| `src/firmware/` | Per-firmware offsets, calibration metadata, and the firmware implementation selector. Only 14.20 is included. |
| `src/webkit/` | The WebKit entry point and the `fontRanges` use-after-free / native read-write stage. |
| `src/native/` | The fast path (`boot.fast.js`), the full diagnostic fallback (`boot.original.js`), and ROP/call/arena helpers. |
| `src/poc/` | Example payload used by the chain. |
| `elfldr.elf` | ELF loader fetched from `/elfldr.elf`; after loading it exposes `socksrv` on TCP 9021. |
| `elfldr-src/` | Matching `elfldr` source snapshot under GPL-3.0-or-later. |

## Request flow

1. The console resolves `manuals.playstation.net` through the host PC's DNS
   responder.
2. The console opens its User's Guide, which requests the guide route over
   HTTPS. `host.py` rewrites `/document/<lang>/ps5/...` to the bundle's
   page (`/index.html` or the requested runtime asset).
3. The page loads `src/main.js`, which checks the firmware and selects the
   fast path (`boot.fast.js`) by default. The `?full=1`/`?debug=1`/`?slow=1`
   query flags select `boot.original.js` for diagnostics; those flags are not
   reachable through the PS5 User's Guide UI (use a direct test load or host
   rewrite). `boot.js` is a legacy copy of `boot.original.js` and is not loaded.
4. The page posts progress to `/beacon/*`, which `host.py` prints and appends
   to the local `beacons.log`.
5. Near the end of the chain the page fetches `/elfldr.elf`, loads it into the
   shellcode mapping, and starts it. The console then listens for payloads on
   TCP 9021.

All runtime URLs are served from the repository root. The chain does not
depend on an external server, PSN account, or game.

## Chain stages

The bundle implements the following stages in one browser process:

1. **WebKit fontRanges UAF** — a `CSSFontFace` / `fontRanges` lifetime bug
   provides a directed write into a controlled native structure.
2. **Native control flow** — the write is used to reach a `setjmp`/`longjmp`
   style stack pivot and a short ROP/SROP sequence.
3. **GPU stale-PTE fd-table reclaim** — a stale GPU page-table entry is
   retargeted to reclaim a file-descriptor table entry and construct a fake
   `struct file` / pipe.
4. **Kernel read/write** — the fake pipe provides kernel memory read and
   write primitives. The chain recovers the KASLR slide and walks page tables.
5. **Credential patch** — the current `ucred` is patched to root-equivalent
   credentials and capabilities.
6. **Physical write to `security_flags`** — a GPU VMID walk and leaf patch
   are used to DMA-write the page holding `security_flags`, temporarily
   enabling the console's debug settings for this boot.
7. **Sandbox escape** — the chain walks the process list, locates the
   SceShellUI page tables, and swaps the filedesc root/working-directory
   vnodes so the process leaves the sandbox.
8. **Native shellcode** — a `jitshm` shared mapping provides a writable and
   executable region for small native stubs.
9. **ELF loader** — `elfldr.elf` is fetched, loaded, and executed; it starts
   `socksrv` on TCP 9021.

The modifications are temporary. A reboot restores the normal console state.
The bundle does not include or require `kstuff`.

## Trust boundaries and safety

- The DNS responder and HTTPS server are intended for a local, trusted LAN.
- The self-signed certificate is for the User's Guide route; accept it only
  on that route and only for your own host.
- TCP 9021 is an unauthenticated root-level payload interface once the chain
  finishes. See [`payloads.md`](payloads.md) for the security warning.
- Do not use this on hardware you do not own, on an untrusted network, or
  while exposed to the internet.
- The chain can crash the console. Close the User's Guide completely and
  reopen it (or power-cycle) between attempts; do not run a second payload on
  the same boot after a failure.

See [`verification.md`](verification.md) for what has been verified and
[`troubleshooting.md`](troubleshooting.md) for failure diagnosis.
