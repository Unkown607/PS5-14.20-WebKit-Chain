# Verification

## What "verified" means here

"Verified" means the bundle reached the end of the chain on a **retail PS5
Pro running firmware 14.20**, served through `host.py` and the console's
**Settings → User's Guide** route, with the expected progress markers and a
clean final verdict.

It does **not** mean every console, timing, network, or firmware revision has
been tested. The release was verified on one retail PS5 Pro on 2026-12-21.
Other PS5 models and all other firmware versions are untested; the bundle
rejects firmware other than 14.20.

## What was exercised

The verified runs in
[`../evidence/14.20-verified-run.log`](../evidence/14.20-verified-run.log)
cover:

- firmware gate and entry through the User's Guide route;
- the WebKit `fontRanges` UAF and native control-flow stages;
- GPU stale-PTE reclaim, fake pipe kernel read/write, and the `ucred` patch;
- the temporary GPU physical write to the `security_flags` page;
- filedesc root/working-directory swap and sandbox escape;
- `jitshm` native shellcode execution;
- fetching and loading `/elfldr.elf` from the bundle root;
- accepting both a raw ELF upload and an HTTPS URI payload on TCP 9021.

The key beacons and final `VERDICT` are recorded in the sanitized excerpt.
Raw beacon logs are kept locally and are not part of the repository.

The current `boot.fast.js` also includes the P12FD fd-table boundary adaptation
(`g3 = 0x7ff - g2`; commit `9a86d34`). The commit records a live verification on
PS5 Pro 14.20 (`p12fd-free-reclaim g3=0x7ff lastB=0x800`, `P12FD_GPU_WRITE`,
`p12esc2-elx-ret out=0`), but no separate sanitized excerpt was added to
`evidence/` for that later change. Verify hashes against the current commit's
README table.

## Hashes and provenance

Release-file hashes are listed in the **Hashes** section of the
[`README.md`](../README.md). `elfldr.elf` provenance is documented there and
in [`payloads.md`](payloads.md). Always compare a downloaded bundle against
the hashes for the release commit; an uncommitted working tree is not a
release.

## Reproducing the check

1. Start `host.py` on a trusted LAN and point the console DNS at the host PC.
2. Open the User's Guide and accept the local certificate once.
3. Watch the host terminal for the progress beacons and the final
   `VERDICT` line, and confirm the page reports the ELF fetch, load, and
   return markers shown in the README.
4. Confirm TCP 9021 accepts a payload after `elfldr` has started.
5. Reboot the console when finished.

## Limitations

- One console model (PS5 Pro) and one firmware version (14.20).
- Success depends on a fresh page load; cache and stale pages can hide a
  failed attempt.
- The chain is temporary per boot and can crash the console.
- No guarantee is made about payloads other than the shipped loader.
- The excerpt is sanitized: it omits raw client addresses, full user agents,
  certificates, and console identity data.
