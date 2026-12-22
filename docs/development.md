# Development

## Bundle layout

The runtime is served from the repository root:

- `host.py` — DNS responder, HTTPS server, and `/beacon/*` sink.
- `index.html` — entry page for the User's Guide route.
- `src/` — browser bundle, including `firmware/offsets/14.20.js`,
  `firmware/calibration/14.20.js`, the WebKit stages, and the native stages.
- `elfldr.elf` — the ELF loader fetched from `/elfldr.elf`.
- `elfldr-src/` — matching source under GPL-3.0-or-later.
- `evidence/` — sanitized verification records.
- `docs/` — architecture, payload, verification, development, and
  troubleshooting notes.

Keep the URL contract intact when editing: `/index.html`, `/src/...`,
`/elfldr.elf`, and `/beacon/*` must continue to resolve through `host.py`.

## Running the host locally

No console is needed to test the server and static bundle:

```sh
python3 host.py --port 8443 --no-dns --ip 127.0.0.1
```

Then, from another terminal:

```sh
curl -k -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/document/en/ps5/index.html
curl -k -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/src/main.js
curl -k -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/elfldr.elf
curl -k -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/beacon/test
```

Expected: `200`, `200`, `200` (with the ELF's expected length), and `204`.
Also check that `certs/` and `beacons.log` are not tracked by git and are
rejected by the server.

## Checks before submitting a change

```sh
# JavaScript syntax
for f in $(find src -name '*.js' | sort); do node --check "$f"; done

# Python syntax
python3 -m py_compile host.py
```

Do not run a release against an uncommitted working tree; verify the commit
and hashes in [`verification.md`](verification.md) first.

## Debug fallback

`src/main.js` selects `src/native/boot.fast.js` by default. Add `?full=1`,
`?debug=1`, or `?slow=1` to the page URL (or use the
`fontranges-native.html` compatibility page with those flags) to select
`src/native/boot.original.js` for slower diagnostics. `src/native/boot.js` is a
legacy copy of `boot.original.js` and is not loaded by `main.js`.

The PS5 User's Guide route has no address bar and requests a fixed guide path, so
those query flags are not selectable from the console UI. Use the fallback only
via a direct test load (for example `fontranges-native.html?full=1` on the host)
or a host-side rewrite; the default release path from the guide is `boot.fast.js`.

## Offsets and calibration

Firmware-specific data lives in:

- `src/firmware/offsets/14.20.js`
- `src/firmware/calibration/14.20.js`
- `src/firmware/impl.js`

This repository supports only 14.20. Do not add other firmware files to the
release bundle. Update offsets/calibration and their documentation together,
and re-verify on a console before changing the hashes in the README.

## Building `elfldr`

Normal users do **not** need the PS5 payload SDK to run this bundle; it is only
needed if you want to rebuild `elfldr.elf`. `elfldr-src/` is a snapshot of
[ps5-payload-dev/elfldr](https://github.com/ps5-payload-dev/elfldr) commit
`569a642092ede64a5fc15f5f859d810bc20fe6e3` (v0.50). Follow its
[`README.md`](../elfldr-src/README.md) and keep its GPL-3.0-or-later license.
Build it with a matching PS5 payload SDK, copy the resulting ELF to
`elfldr.elf`, update the provenance and hashes in the README, and verify that
the server still returns the expected length at `/elfldr.elf`.

## Repository hygiene

`certs/`, `beacons.log`, and other local runtime output are ignored by
`.gitignore` and must never be committed. Do not add raw logs, console
identities, or personal data to docs or evidence; see
[`../evidence/README.md`](../evidence/README.md).
