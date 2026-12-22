# Security Policy

## Supported versions

This repository is a research release for **PS5 Pro on retail firmware 14.20
only**. Other firmware versions are not supported and are rejected by the
bundle. There is no long-term support commitment.

## Reporting a vulnerability

Please do **not** open a public GitHub issue for an undisclosed vulnerability
in this repository. Use GitHub's private vulnerability reporting:

1. Open the repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Include the affected file and commit, the impact, a minimal reproduction,
   and a suggested fix if you have one.

Do not include console identities, certificates, private keys, raw beacon
logs, console IP/MAC addresses, serial numbers, or per-user home IDs in a
report. Redact them or describe the issue abstractly.

In scope: `host.py`, the browser bundle under `src/` and the HTML entry pages,
the documentation, and the `elfldr` integration instructions.

Out of scope: vulnerabilities in Sony firmware or the console itself, and
issues in third-party projects. Report those to the relevant vendor or
upstream project. Please also read the upstream `elfldr` security policy and
license in [`elfldr-src/README.md`](elfldr-src/README.md).

## Use on your own console

This project is intended for security research on hardware you own. It does
not bypass licenses or enable piracy, and it does not require a PSN account.
The chain modifies kernel memory, is temporary per boot, and can crash the
console; a reboot restores the normal state.

When the chain finishes, `elfldr` starts an unauthenticated, root-level payload
server on TCP 9021. Use it only on a trusted local network, never expose it to
the internet, and reboot the console when you are finished. See
[`docs/payloads.md`](docs/payloads.md) for details.

## Licenses

The repository code is licensed under the MIT License; see [`LICENSE`](LICENSE).
`elfldr-src/` is third-party code under GPL-3.0-or-later and keeps its own
license and provenance; see [`elfldr-src/LICENSE`](elfldr-src/LICENSE).
