# Sending payloads after the chain

When the chain completes, `elfldr` has started `socksrv` on **TCP 9021** on
the console. The root [`README.md`](../README.md) covers the basic upload
commands; this page documents the interface and its risks.

## Protocol

`socksrv` accepts an ELF payload in one of three forms:

1. **Raw ELF bytes** written to the TCP connection.
2. **An HTTP(S) URL** written as a line (for example
   `https://<PC-IP>:8443/payload.elf`); the console fetches the ELF.
3. **A console file path** written as a line, for example
   `file:/data/payload.elf`.

Payload output is returned over the same TCP connection. The listener is
started in the background by `elfldr`; it remains available until the next
reboot or until the loader process exits.

## Examples

Raw ELF upload:

```sh
nc -N <PS5-IP> 9021 < payload.elf
# On older netcat implementations:
nc -q0 <PS5-IP> 9021 < payload.elf
```

Fetch an ELF from your host:

```sh
echo "http://<PC-IP>:8000/payload.elf" | nc -N <PS5-IP> 9021
# or
curl "http://<PS5-IP>:9021?uri=http://<PC-IP>:8000/payload.elf"
```

If you use an HTTP URI payload, serve the file from a trusted host and allow
that port in the host firewall. The verified release test also exercised an
HTTPS URI served by `host.py`; see
[`../evidence/14.20-verified-run.log`](../evidence/14.20-verified-run.log).

Start a payload already stored on the console:

```sh
echo "file:/data/payload.elf" | nc -N <PS5-IP> 9021
```

Use a fresh console connection for each payload and capture its output
locally. A payload runs in its own process, but a crashing payload can still
take the console down; see the troubleshooting guide before retrying.

## Security warning

TCP 9021 is an **unauthenticated root-level payload server** bound to the
console's network interface. Anyone on your LAN who can reach that port can
send code to the console.

- Use it only on a trusted local network.
- Never expose the port to the internet or forward it through a router.
- Do not run the chain on shared or untrusted Wi-Fi.
- Reboot the console when you are done to remove the temporary state.

## ELF loader provenance

`elfldr.elf` was built from
[ps5-payload-dev/elfldr](https://github.com/ps5-payload-dev/elfldr) commit
`569a642092ede64a5fc15f5f859d810bc20fe6e3` (v0.50). The matching source is
in [`../elfldr-src/`](../elfldr-src/) under GPL-3.0-or-later; see
[`../elfldr-src/LICENSE`](../elfldr-src/LICENSE) and the hashes in the
[`README.md`](../README.md).

The ELF loader is the only payload shipped by this bundle. Any other payload
you send is your responsibility; verify its source and license.
