# Contributing

Thanks for helping improve the PS5 14.20 WebKit chain bundle.

## Scope

- This repository targets **PS5 Pro firmware 14.20 only**.
- Do not add firmware files for other versions, `kstuff`, or unrelated
  jailbreak components.
- Keep the public bundle self-contained: the WebKit chain, the ELF loader, and
  the documentation needed to run them.

## Before opening a pull request

1. Open an issue first for larger changes, layout changes, or anything that
   touches the runtime files or `host.py`.
2. Keep the runtime URL contract working:
   - `/index.html` (served for the User's Guide route),
   - `/src/...`,
   - `/elfldr.elf` (fetched root-absolutely),
   - `/beacon/*`,
   - and the console-side TCP 9021 payload server started by `elfldr`.
3. Do not commit certificates, private keys, `beacons.log`, raw beacon or
   console logs, console IP/MAC addresses, serial numbers, per-user home IDs,
   host paths, `.env` files, or other personal data.
4. Do not edit the sanitized excerpt in `evidence/` unless you are adding a
   reviewed, redacted provenance record. Raw logs belong outside git.
5. If you change a verified runtime file, update the hashes and provenance in
   [`README.md`](README.md) and [`docs/verification.md`](docs/verification.md)
   in the same pull request. Verify against the release commit, not an
   uncommitted working tree.
6. Keep third-party code under its original license with clear provenance.
   `elfldr-src/` remains GPL-3.0-or-later; see
   [`elfldr-src/LICENSE`](elfldr-src/LICENSE).
7. Report security issues privately as described in
   [`SECURITY.md`](SECURITY.md), not in a public issue or pull request.

## Offline checks

No console is required for these checks:

```sh
# JavaScript syntax
for f in $(find src -name '*.js' | sort); do node --check "$f"; done

# Python syntax
python3 -m py_compile host.py

# Local host smoke test (no DNS, high port)
python3 host.py --port 8443 --no-dns --ip 127.0.0.1
```

While the local server is running, verify the runtime routes:

```sh
curl -sk -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/document/en/ps5/index.html
curl -sk -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/src/main.js
curl -sk -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/elfldr.elf
curl -sk -o /dev/null -w '%{http_code}\n' \
  https://127.0.0.1:8443/beacon/test
```

The expected statuses are `200` for the page, script and ELF, and `204` for
the beacon sink. Also confirm that `certs/` and `beacons.log` are not tracked
and are rejected by the server.

## Documentation

Documentation in this repository is in English. Keep the root README as the
single entry point and put deeper explanations under `docs/`. Use relative
links and check that new paths exist before submitting.
