# cloudflared — Cloudflare Tunnel

cloudflared runs an outbound-only connection from this host to Cloudflare's
edge. No port is exposed by this container and no router port-forward is
needed — Cloudflare terminates public HTTPS for the hostname(s) configured
in `config/config.yml` and relays traffic over the tunnel to whatever local
service that file's ingress rules point at. Typical use: publishing one
webhook-style backend (for example a voice-assistant skill endpoint) without
opening a port on the router.

- **Home page / docs:** <https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/>
- **GitHub:** <https://github.com/cloudflare/cloudflared>
- **Docker image:** `cloudflare/cloudflared`

---

## Attribution

**cloudflared** is developed and maintained by Cloudflare, Inc. and made
available under the [Apache License 2.0](https://github.com/cloudflare/cloudflared/blob/master/LICENSE).

---

## Setup (one-time, before first start)

Requires a Cloudflare account with the domain you're routing through
already added as a zone (the same one `remote_access/cloudflare-ddns`
already manages).

1. **Authenticate the CLI** — this opens a browser to authorize:

   ```bash
   docker run --rm -it -v "$(pwd)/config:/etc/cloudflared" cloudflare/cloudflared \
     tunnel login
   ```

   (Or use a locally-installed `cloudflared` binary if you have one — the
   result lands in the same `config/` either way; adjust the `-v` mount to
   wherever it writes `cert.pem`.)

2. **Create the tunnel:**

   ```bash
   docker run --rm -it -v "$(pwd)/config:/etc/cloudflared" cloudflare/cloudflared \
     tunnel create <tunnel-name>
   ```

   This writes `config/<tunnel-id>.json` (the credentials file) and prints
   the tunnel ID — note it for the next step.

3. **Supply the ingress config** — write `config/config.yml` with the
   tunnel ID and credentials filename from step 2 and one ingress rule per
   hostname you publish, ending with the catch-all `- service: http_status:404`.
   The file is gitignored here because it names internal service ports;
   keep a backup of it outside the repo.

4. **Route DNS** — creates the CNAME record in the zone this tunnel targets:

   ```bash
   docker run --rm -it -v "$(pwd)/config:/etc/cloudflared" cloudflare/cloudflared \
     tunnel route dns <tunnel-name> <hostname>.<your-domain>
   ```

   Confirm `<your-domain>` is the zone `remote_access/cloudflare-ddns`
   already manages (Cloudflare dashboard → DNS) before running this.

5. **Start it:**

   ```bash
   ./start.sh
   ```

6. **Verify from outside your LAN** (mobile data, not home WiFi):

   ```bash
   curl -s https://<hostname>.<your-domain>/<health-path>
   ```

---

## Scripts

### `./start.sh`

Validates `config/config.yml` exists, then starts the container.

### `./stop.sh`

Stops the container. `config/` (tunnel identity + credentials) is preserved.

### `./teardown.sh`

Interactive removal of the container/image/network. Does **not** delete the
tunnel from your Cloudflare account or `config/` on disk — see the script's
header comment for how to fully retire a tunnel.

---

## Architecture

```text
External caller (e.g. a webhook) → https://<hostname>.<domain> (Cloudflare edge, TLS terminated)
                                          └─► outbound tunnel (this container)
                                                └─► http://host.docker.internal:<backend-port> (your local service)
```

No inbound port is ever opened on this host or router — the tunnel is
initiated outbound from here to Cloudflare, the reverse of a normal
port-forward.

---

## Cheat Sheet

### Logs

```bash
docker compose -p cloudflared logs -f
```

### Check tunnel status

```bash
docker run --rm -v "$(pwd)/config:/etc/cloudflared" cloudflare/cloudflared \
  tunnel info <tunnel-name>
```

### Add another route later

Add another `hostname:`/`service:` pair to `config/config.yml`'s `ingress:`
list (before the catch-all `service: http_status:404` entry, which must
stay last), then `docker compose -p cloudflared up -d --force-recreate` and
`tunnel route dns <tunnel-name> <new-hostname>` for the new hostname.
