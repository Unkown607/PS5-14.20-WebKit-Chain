# Evidence

This directory holds **sanitized** verification records for the release. It is
not a raw log archive.

## Contents

- `14.20-verified-run.log` — excerpt of two verification runs on a retail
  PS5 Pro running firmware 14.20, including the key progress beacons, the
  final `VERDICT`, and the TCP 9021 payload-upload results.

## Redaction and provenance rules

- Raw `beacons.log` files, host terminal captures, certificates, private keys,
  and full client metadata stay local and are never committed.
- Records here omit client IP addresses, full user-agent strings, certificates,
  and console identity data. Do not add them back.
- Keep the run date, firmware, console model, and the verification outcome.
  A run ID may be included only when it is part of an already reviewed release
  record.
- Do not edit historical evidence to match a new change. Add a new reviewed
  record and update the hashes and verification notes in the root
  [`README.md`](../README.md) and [`docs/verification.md`](../docs/verification.md).
- Evidence demonstrates a specific verified run; it is not a substitute for
  independent reproduction. See [`docs/verification.md`](../docs/verification.md)
  for scope and limitations.

Never commit certificates, keys, raw beacon logs, console IP/MAC addresses,
serial numbers, per-user home IDs, or host-specific paths.
