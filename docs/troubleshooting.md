# Troubleshooting

Start with the short table in the root [`README.md`](../README.md). This page
expands the common failure paths.

## The PS5 does not load the page

- Confirm `host.py` is running with root/admin rights; it needs UDP 53 and
  TCP 443.
- Confirm the PS5 has the host PC IP as **Primary DNS** and `0.0.0.0` as
  **Secondary DNS**. Re-apply the connection settings after changing DNS.
- Confirm the host firewall allows UDP 53 and TCP 443 from the console.
- Confirm `host.py` prints the intended `--ip`. If it detects the wrong
  interface, pass `--ip <PC-LAN-IP>` explicitly.
- Open **Settings → User's Guide** again, or power-cycle the console if DNS
  was changed while it was connected.

## The page shows `Unsupported firmware`

The bundle supports PS5 firmware 14.20 only. The console must be a PS5 Pro on
retail 14.20; other firmware is rejected before the chain runs.

## Certificate prompt or HTTPS error

Accept the self-signed certificate on the first User's Guide load. If it was
dismissed, close and reopen **User's Guide** completely. The host certificate
is generated locally under `certs/`; it is not a public certificate.

## The chain starts but stops or never finishes

- Set the PS5 DNS correctly and open the User's Guide route; do not load the
  page from a stale tab.
- Close **User's Guide** completely and reopen it from Settings to force a
  fresh WebContent process. Do not use reload.
- If a run fails or crashes the page, power-cycle the console and open the
  User's Guide again. Do not send a second payload on the same boot.
- Watch the host terminal for progress beacons. A long step can make the page
  look unresponsive; the final markers and `VERDICT` line are authoritative.
- Make sure the host PC remains on and reachable for the whole run.

## No beacons appear on the host

- Confirm the console actually resolves the guide hostname to the host PC.
- Check that HTTPS traffic reaches TCP 443 and that the local firewall does
  not block it.
- Confirm `host.py` is the process serving the bundle; if another service is
  using port 443, stop it or choose a different test setup.
- Check the page is a fresh load from this bundle rather than an old cached
  page.

## `/elfldr.elf` fetch fails (404 or wrong length)

- Serve the repository root with `host.py`; `/elfldr.elf` is fetched from the
  server root.
- Confirm `elfldr.elf` exists at the repository root and matches the hash and
  length in the README.
- If you moved or renamed files locally, restore the documented layout.

## Port 9021 is closed

- Wait for the final `p12esc2-elx-ret` marker and `VERDICT` line before testing
  port 9021.
- Confirm the page was kept open through the ELF-loading stage.
- Reopen **User's Guide** and let the chain finish again if the loader did not
  start.
- Check that the host/console network allows TCP 9021 in both directions.
- Remember that a reboot removes the temporary listener; rerun the chain
  after a reboot.

## Local server test fails

Run the smoke test without DNS:

```sh
python3 host.py --port 8443 --no-dns --ip 127.0.0.1
```

Then check, from another terminal:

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

`certs/` and `beacons.log` should not be served as bundle content. If a port
is already in use, stop the conflicting service or use a high port for the
local check.

## Still stuck

Collect only non-sensitive observations: the firmware version, the page
message, the host terminal's coarse progress point, and whether the console
stayed responsive. Do not post raw logs, certificates, console IP/MAC
addresses, serial numbers, or per-user home IDs in a public issue. For a
suspected security issue, follow [`../SECURITY.md`](../SECURITY.md).
