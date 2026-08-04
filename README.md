# ⛏️ LazyCraft Launcher

> **"You ask to play, we host for you."**

A web-based Minecraft server launcher that automates the boring parts: installing Java, fetching the right server jar, opening the port, and keeping backups. Run one command, then use it from your browser.

![License](https://img.shields.io/badge/license-MIT-green)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)
![TypeScript](https://img.shields.io/badge/TypeScript-5.4-blue)

---

## Features

**Server setup**
- Downloads and manages a portable Java runtime (Adoptium Temurin 21) if you don't have one
- Provisions server jars for **Vanilla**, **Paper**, **Forge**, and **Fabric**
- Resolves `latest` automatically, or pins any specific Minecraft version
- Verifies downloads by checksum and reuses the existing jar when nothing changed
- Generates `server.properties` from a game profile preset

**Networking**
- Detects LAN and public IP
- Attempts UPnP port mapping, with retries
- Adds OS-specific firewall rules
- Tests whether the port is actually reachable from outside
- Falls back to printed manual instructions whenever automation fails

**Running the server**
- Live console with command input
- Player list, uptime, memory, and status polling
- Start / stop / restart from the browser
- Automatic backup on shutdown, plus manual backups and restore
- Rolling retention of the 7 most recent backups

**Interface**
- Minecraft-themed web UI, no build step and no runtime CSS framework
- Works offline apart from the webfont
- REST API underneath, so the UI is optional

---

## Requirements

- **Node.js** 18 or newer
- Java is *not* required — the launcher downloads a JRE if it can't find one

## Quick start

```bash
git clone https://github.com/zaydiscold/LazyCraftLauncher.git
cd LazyCraftLauncher
npm install
npm run build
npm start
```

Your browser opens `http://127.0.0.1:8765`. First run walks you through a setup wizard; after that the same URL goes straight to the dashboard.

### Command line

```bash
npm start                 # web UI (default)
npm start -- --api-only   # no browser, for headless boxes
npm start -- --help
```

---

## Server types

| Type | Source | Notes |
|---|---|---|
| Vanilla | Mojang version manifest | SHA-1 verified |
| Paper | [PaperMC Fill v3 API](https://fill.papermc.io) | Picks the latest stable build, SHA-256 verified |
| Forge | Forge promotions + Maven | Falls back to the installer if the direct jar is unavailable |
| Fabric | [Fabric meta API](https://meta.fabricmc.net) | Thin launcher; fetches loader and vanilla jar on first start |

Choosing `latest` resolves to the newest stable release for that server type — pre-releases and snapshots are skipped.

---

## Configuration

Settings persist to `.lazycraft.yml` in the project root:

```yaml
version: 1.0.0
serverType: vanilla          # vanilla | paper | forge | fabric
minecraftVersion: latest     # version string or "latest"
worldPath: ./world
isNewWorld: true
port: 25565                  # 1024-65535
ramGB: 4
profile: survival-default    # survival-default | creative-flat | hardcore-minimal
upnpEnabled: true
backupOnExit: true
eulaAccepted: true
lastRun: 2026-01-01T12:00:00Z
```

### Profile presets

| Profile | Mode | Difficulty | Notes |
|---|---|---|---|
| `survival-default` | Survival | Normal | PvP on, 16-block spawn protection |
| `creative-flat` | Creative | Peaceful | Flat world, flight enabled |
| `hardcore-minimal` | Hardcore | Hard | One life, 4-block spawn protection |

Presets live in `templates/profiles/` — add a YAML file there to define your own.

---

## REST API

The API listens on `127.0.0.1:8765` and rejects non-local requests. There is no
authentication, because it is not reachable off the machine.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/status` | Server status, players, memory, network |
| `GET` | `/config` | Current configuration |
| `POST` | `/config` | Save configuration |
| `GET` | `/system` | Detected RAM, CPU, OS, Java |
| `GET` | `/health` | Health check |
| `GET` | `/backups` | List available backups |
| `POST` | `/action/start` | Start the server (202, async) |
| `POST` | `/action/stop` | Stop gracefully (202, async) |
| `POST` | `/action/restart` | Restart (202, async) |
| `POST` | `/action/backup` | Create a backup (202, async) |
| `POST` | `/action/restore` | Restore `{ "filename": "..." }`; requires the server to be stopped |
| `POST` | `/command` | Send `{ "command": "say hi" }` to the console |

```bash
curl -X POST http://127.0.0.1:8765/action/backup
curl http://127.0.0.1:8765/backups
curl -X POST http://127.0.0.1:8765/action/restore \
  -H 'Content-Type: application/json' -d '{"filename":"20260101-1200.zip"}'
```

---

## Backups

Backups are ZIP archives in `backups/`, named by timestamp. Each contains the world
folder plus `server.properties`, `eula.txt`, `ops.json`, `whitelist.json`, and the ban
lists. The 7 most recent are kept; older ones are deleted automatically.

Restoring moves the current world aside to `world-pre-restore-<timestamp>/` before
swapping in the archived one, so a bad restore is recoverable. Stop the server first —
the API returns `409` if it is still running, because replacing region files under a
live server corrupts them.

---

## Development

```
src/
  core/       api, backup, config, detect, downloads, eula, java,
              network, report, run, serverJar, status, world
  platform/   windows, mac
  utils/      constants, date, exec, log, paths, permissions, retry
  types/      shared interfaces
  main.ts     entry point
web/
  index.html
  css/        utilities.css (local utility layer), style.css (theme)
  js/         api, app, wizard, dashboard
templates/    server.properties template + profile presets
```

```bash
npm run build       # compile to dist/
npm run type-check  # tsc --noEmit
npm run watch       # incremental compile
npm run dev         # run from source via ts-node
npm run clean       # remove dist/
```

The front end is plain HTML, CSS, and JavaScript — no bundler, no framework, no build
step. `web/css/utilities.css` provides the handful of layout utilities the markup uses;
edit it directly if you need a new one.

---

## Troubleshooting

**Port 8765 already in use** — another copy is running, or something else holds the port. Change `API_PORT` in `src/utils/constants.ts`.

**Java not found** — the launcher downloads Temurin 21 automatically. If that fails (proxy, no network), install it from [adoptium.net](https://adoptium.net/) and it will be picked up from `PATH`.

**UPnP port mapping failed** — common; many routers disable it. See the options below.

**Server won't start** — check `logs/`. Usual causes: too little RAM (allow at least 2 GB), the Minecraft port already in use, or a partial jar download (delete `server.jar` and retry).

**Web UI won't load** — confirm the API started, then open `http://127.0.0.1:8765` directly.

### Manual firewall rules

```cmd
:: Windows (as Administrator)
netsh advfirewall firewall add rule name="LazyCraftLauncher" dir=in action=allow protocol=TCP localport=25565
```

```bash
# macOS
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add /usr/bin/java
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --unblock /usr/bin/java

# Linux
sudo ufw allow 25565/tcp          # or:
sudo iptables -A INPUT -p tcp --dport 25565 -j ACCEPT
```

### When port forwarding won't work

Forward TCP 25565 to your machine's LAN IP in your router's admin page, or skip
forwarding entirely and put everyone on the same virtual network with
[Tailscale](https://tailscale.com/) or [ZeroTier](https://www.zerotier.com/) — then
players connect using the LAN address.

### Logs

```bash
tail -f logs/lazycraft-*.log
```

---

## Roadmap

- [ ] Plugin and mod management
- [ ] Restore UI in the dashboard (the API endpoint exists)
- [ ] Discord webhooks for server events
- [ ] Multi-server management
- [ ] Performance graphs

---

## Contributing

Issues and pull requests are welcome. For bugs, please include your OS, Node version,
what you did, what happened, and the relevant part of `logs/`.

## License

MIT. See [LICENSE](LICENSE).

## Acknowledgments

Minecraft is a product of Mojang Studios; this project is unaffiliated. Thanks to
[Adoptium](https://adoptium.net/), [PaperMC](https://papermc.io/),
[FabricMC](https://fabricmc.net/), [MinecraftForge](https://minecraftforge.net/), and
[Fastify](https://fastify.dev/).
