# Run on a Raspberry Pi

The app, Postgres and Redis on a Raspberry Pi at home, always on, so there is no cold start.
The path: browser -> Vercel (the page) -> Cloudflare Tunnel -> the app on the Pi. The Pi
connects out to Cloudflare, so the router needs no open port.

Learned in [chatgpt-lab](https://github.com/dw2kim/chatgpt-lab) and
[ticketmaster-lab](https://github.com/dw2kim/ticketmaster-lab), which both run this way on a
Pi 5 (8 GB, 64-bit Raspberry Pi OS, Docker).

## Cost

$0 a month on free plans, plus the Pi, its power, and a domain whose DNS is on Cloudflare.

## Before going public

There is no login: anyone with the URL can call every endpoint, in a loop.

- **Limit what a stranger can create** (e.g. at most 5,000 demo rows, then 429) and delete old
  rows on a schedule. Otherwise a script can fill the disk.
- **Turn off endpoints the demo does not need**, above all ones that change shared data or
  add Redis keys that never expire.
- **Demo data only.** There are no backups.
- **Never commit** the Pi's address, passwords or the tunnel token. This guide uses
  placeholders; keep it that way in a public repo.

## 1. Name the lab (Terminal 2, on the laptop, repo root, once)

Replace `mylab` with the topic, in the setup and in this guide:

```bash
sed -i '' 's/mylab/url-shortener/g' deploy/pi/compose.yaml docs/deploy-pi.md
```

## 2. Start the tunnel (once per Pi)

Already have a tunnel on this Pi? Skip this step. If its network is not called `tunnel`, see
`TUNNEL_NETWORK` in step 3.

1. Cloudflare dashboard -> **Networking** -> **Tunnels** -> create one. The install command it
   shows ends with the token (`eyJ...`): do not run the command, copy only the token. Anyone
   who has it can run the tunnel.
2. Set `PI` to your own user and address, then copy the file over:

```bash
PI=user@pi-address
```

```bash
ssh "$PI" mkdir -p labs/tunnel
```

```bash
scp deploy/pi/tunnel.yaml "${PI}:labs/tunnel/compose.yaml"
```

3. **On the Pi**, run this, paste the token (nothing shows) and press Enter:

```bash
read -rs T && (umask 077; echo "TUNNEL_TOKEN=$T" > ~/labs/tunnel/.env); unset T
```

4. Start it. The tunnel turns **Healthy** in the dashboard:

```bash
ssh "$PI" 'cd ~/labs/tunnel && docker compose up -d'
```

## 3. Start the lab (Terminal 2, on the laptop, repo root)

The image is built on the laptop, so the Pi does no heavy work. An Apple silicon Mac builds for
the Pi's CPU type (arm64); on another machine add `--platform linux/arm64`.

```bash
PI=user@pi-address
```

```bash
docker build -t mylab .
```

```bash
docker save mylab | gzip -1 | ssh "$PI" docker load
```

First time only: make the folder and a random database password, which stays on the Pi:

```bash
ssh "$PI" 'mkdir -p ~/labs/mylab && cd ~/labs/mylab && [ -f .env ] || (umask 077; echo "DB_PASSWORD=$(openssl rand -hex 24)" > ~/labs/mylab/.env)'
```

Two more settings go in that `.env` only when needed:

| Setting | When | Default |
| --- | --- | --- |
| `PI_PORT` | another lab already uses 8080 on the Pi | `8080` |
| `TUNNEL_NETWORK` | your tunnel runs in a network with another name (`docker network ls`) | `tunnel` |

For example:

```bash
ssh "$PI" 'echo PI_PORT=8081 >> ~/labs/mylab/.env'
```

```bash
scp deploy/pi/compose.yaml "${PI}:labs/mylab/"
```

```bash
ssh "$PI" 'cd ~/labs/mylab && docker compose up -d'
```

A new version: build, copy, and `up -d` again. The data stays.

Check it (use your `PI_PORT`), about 15 seconds later:

```bash
ssh "$PI" curl -s localhost:8080/actuator/health
```

Expected: `{"groups":["liveness","readiness"],"status":"UP"}`.

## 4. Make it public (browser, once)

Cloudflare dashboard -> your tunnel -> **Routes** -> **Add route** -> **Published application**:

| Field | Value |
| --- | --- |
| Subdomain, domain | `mylab-api`, your domain |
| Service URL | `http://mylab:8080` |

- The `http://` is required, and it is not `https`: this last hop stays inside the Pi.
- The port is always `8080`, the one inside the container, not `PI_PORT`.
- Saving makes the app public at once.

```bash
curl -s https://mylab-api.example.com/actuator/health
```

Expected: the same line as in step 3.

## 5. The page on Vercel (only if the lab has a `web/` folder)

1. Add `web/vercel.json`, one rewrite per API path, so the page and the API look like one
   origin and Spring needs no CORS setup:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "rewrites": [
    { "source": "/things/:path+", "destination": "https://mylab-api.example.com/things/:path+" }
  ]
}
```

   `:path+` needs at least one part after the slash. A bare `/things` needs its own line.

2. **Merge that first.** Then import the repo in Vercel with **Root Directory** `web`.

## Good to know

- **Home power and internet:** when they are down, the page loads but the API does not answer.
- **Reboot:** everything starts by itself (`restart: unless-stopped`). Measured with two labs on
  a Pi 5: both answered again about 70 seconds after the reboot command.
- **Memory:** a lab uses about 300-400 MB. Raspberry Pi OS ignores `mem_limit` by default
  (`docker info` says "No memory limit support"). To turn it on, add
  `cgroup_enable=memory cgroup_memory=1` to the end of the one line in
  `/boot/firmware/cmdline.txt` (back it up first), reboot, then
  `docker compose up -d --force-recreate`.
- **SD card:** databases wear SD cards out. Use an SSD if the lab stays.
- **No load tests through Cloudflare or Vercel.** Run them on the laptop.

## Stop

```bash
ssh "$PI" 'cd ~/labs/mylab && docker compose down'
```

`down -v` also deletes the data. Delete the route in Cloudflare too.
