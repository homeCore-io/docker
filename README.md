# homeCore — Docker distribution

The images and compose files that run homeCore.

```
browser ─▶ app :3001 ─┬─ /            the web app
                      └─ /api/v1/* ──▶ hc-core ──▶ plugins (child processes)
                                                  └─ embedded MQTT broker
```

Two containers, and that is the whole stack.

| Image | What it is |
|---|---|
| `ghcr.io/homecore-io/hc-core` | The REST/WebSocket API and the embedded MQTT broker. No UI, no plugins. |
| `ghcr.io/homecore-io/hc-web-svelte` | The web app — for the household and for running the house. Its server passes `/api/v1/*` and the event stream through to core, and keeps the app's own data (pages, layouts, displays) in its `/data` volume. |
| `ghcr.io/homecore-io/hc-runtime-python` | Optional. A plugin runtime for plugins written in Python, such as the Assistant. You run it beside the stack or on another machine; see [Plugin runtimes](#plugin-runtimes). |
| `ghcr.io/homecore-io/hc-runtime-node` | Optional. The same for plugins written for Node.js, such as Matter. Host networking. |

**Plugins are not containers.** Install them from the app's Catalog (Settings ›
Plugins › Catalog) and core downloads a signed artifact from the [plugin
registry](https://github.com/homeCore-io/registry), verifies its ed25519
signature, and runs it as a child process. Adding hardware support never means
editing a compose file.

**The proxy is not a convenience.** The app calls `/api/v1` as a *relative*
path and core sends no CORS headers, so the API has to be same-origin with the
app. There is no supported shape where a browser talks to core directly.

---

## Quick start

Everything is in `compose.yml`. Download it and start it; there is nothing to
clone:

```sh
mkdir homecore && cd homecore
curl -fsSLO https://raw.githubusercontent.com/homeCore-io/docker/main/compose.yml

mkdir homecore-data          # as your user; see "File ownership" below
docker compose up -d

cat homecore-data/INITIAL_ADMIN_PASSWORD
```

With Hue, Sonos, WLED, Roku or Ecowitt, download `compose.host.yml` as
`compose.yml` instead (see [Which compose file](#which-compose-file)):

```sh
curl -fsSL https://raw.githubusercontent.com/homeCore-io/docker/main/compose.host.yml -o compose.yml
```

Cloning the repository works the same way, if you'd rather have every file.

Open `https://<host-ip>:8443`, log in with `admin` and that password, then go
to Settings › Plugins › Catalog and install what your hardware needs.

The `proxy` container serves https there with a certificate homeCore makes for
itself, so the browser warns the first time: check the fingerprint against
`docker logs hc-proxy 2>&1 | grep fingerprint` and go on, or trust the
certificate on each device. For a certificate every device trusts, set a
domain and a DNS provider in `.env` (Let's Encrypt, renewed on its own). See
[HTTPS](https://homecore.io/docs/getting-started/https).
`http://<host-ip>:3001` keeps working too.

### Deploying through a stack manager

Dockhand, Portainer and anything else that hands the file to the engine rather
than running `docker compose` will also work — but paste the file *whole*. The
`networks:` block at the bottom of `compose.yml` is load-bearing when deployed
this way, and dropping it produces the failure described under
[Troubleshooting](#troubleshooting).

There is no repo to clone in that shape, which is deliberate: nothing in these
files bind-mounts anything that only exists in a checkout.

## Which compose file

| File | Networking | Use it when |
|---|---|---|
| `compose.yml` | bridge | **Start here.** |
| `compose.host.yml` | host | You have Hue, Sonos, WLED, Roku or Ecowitt — or discovery found nothing. |
| `compose-dev.yml` | bridge | You want the `:dev` tag, built from develop on request. |
| `compose.runtime-python.yml` | bridge | Add-on, any machine: a runtime for Python plugins. |
| `compose.runtime-node.yml` | host | Add-on, any machine: a runtime for Node.js plugins (Matter needs host networking). |
| `compose.esphome.yml` | host | Add-on: ESPHome's Device Builder, to keep, build and flash your ESPHome boards' YAML. |

The distinction that matters is **discovery**. Hue, Sonos, WLED and Roku find
devices over mDNS/SSDP, which is multicast — and a Docker bridge network does
not carry it. On `compose.yml` those plugins install and run happily and then
find nothing at all. Sonos also serves UPnP event callbacks and has to advertise
an address the speakers can reach back on, which a NATed container IP is not.

Plugins that reach out over ordinary TCP or HTTP — YoLink, Lutron, Caseta, ISY,
Z-Wave — are fine on the bridge setup, because outbound connections NAT out of
a container without help.

**Ecowitt is not one of them**, and used to be listed here as if it were. Two of
its three paths need more than outbound TCP:

- *Gateway discovery* is a UDP broadcast to `255.255.255.255:45000`. A bridge
  network does not forward broadcast any more than it forwards multicast, so
  `discover_gateways` returns nothing however many gateways are on the LAN.
- *Receiving* uploads means the gateway opens a connection **to** homeCore, on
  `[ecowitt].listen_port` (default `8888`). This file does not publish that
  port, so nothing outside the container can reach it — setting
  `bind_addr = "0.0.0.0"` alone is not enough here, which it would be on bare
  metal.
- *Polling* is the exception and works on the bridge unchanged: set
  `[ecowitt].gateway_ip` and the plugin fetches from the gateway over ordinary
  outbound HTTP.

So on `compose.yml`: set `gateway_ip`, or publish `8888` and set `bind_addr`.
On `compose.host.yml` all three work as documented.

`compose.host.yml` is Linux only. Docker Desktop on macOS and Windows runs
containers inside a VM, so host networking there does not reach the LAN's
multicast traffic and the file will not do what it exists for.

## Configuration

There is nothing to mount. The image seeds `config/homecore.toml` inside
`homecore-data` on first boot, and the default is correct as shipped: core
serves no UI (the app does), declares no plugins, and points at the signed
registry. Edit that file and `docker compose restart homecore`; it is yours
after first boot and is never overwritten.

### Ports

`HC_WEB_PORT` (default 3001) and `HC_API_PORT` (default 8080) move the stack
off a busy host without editing a file:

```sh
HC_WEB_PORT=8800 HC_API_PORT=8801 docker compose up -d
```

**They mean different things in the two networking modes**, which is worth
knowing before you change one:

| | `compose.yml` / `compose-dev.yml` (bridge) | `compose.host.yml` (host) |
|---|---|---|
| `HC_WEB_PORT` | Published side of `HC_WEB_PORT:3000`. The app stays on 3000 inside. | The port the app itself binds, straight on the host. |
| `HC_API_PORT` | Published side of `HC_API_PORT:8080`. Core stays on 8080 inside. | Tells the app where core is. Core binds whatever `[server] port` says, so set this to match. |

Host mode has no port mappings at all, so nothing gets remapped for you: if
something else owns a port, move it here *and* in core's config.

### Layout

Everything lives under the single bind-mount:

```
./homecore-data/
├── INITIAL_ADMIN_PASSWORD     printed on first boot; delete it after logging in
├── config/homecore.toml       seeded by the image on first boot; edit freely
├── config/plugins/            per-plugin configs, seeded on install
├── data/state.redb            device registry
├── data/history.db            time-series history
├── data/jwt_secret            generated, 0600
├── plugins/<id>/<version>/    installed plugin binaries, previous versions kept
├── rules/                     automation rules, hot-reloaded
└── logs/
```

The app keeps its own data — pages, people's Homes and phone bars, displays,
the house's look — in the `app-data` volume, not the bind-mount: homeCore's
backup doesn't hold it. Settings → Data & backups in the app saves it to a file.

### File ownership

`mkdir homecore-data` as yourself is the entire setup. The entrypoint starts as
root, reads the bind-mount's owner UID, and `su-exec`s to it before writing
anything — so files stay editable without sudo. If the directory does not exist
Docker creates it root-owned, and the entrypoint chowns it to
`HOMECORE_UID:HOMECORE_GID` (default `1000:1000`).

### The MQTT broker

Core embeds an MQTT broker on 1883. `compose.yml` publishes the port
(`HC_BROKER_PORT`), but out of the box nothing answers on it: the broker binds
loopback inside the container, where core's own plugins reach it as children
in the same network namespace.

A plugin runtime, or a LAN device such as Tasmota, Shelly or ESPHome, needs the
broker on the network. The Plugin runtimes screen (a button on Settings ›
Plugins) offers **Open the broker to the network**, which sets
`[broker] host = "0.0.0.0"`, adds a login if there is none, and restarts core;
every runtime and plugin then logs in with its own password. Core refuses to
start if you bind the broker to a non-loopback address with no clients
configured, rather than quietly running an open broker;
`HC_ALLOW_ANONYMOUS_REMOTE_BROKER=1` overrides that if you genuinely mean it.

## Plugin runtimes

Plugins written in Python or for Node.js run in a runtime container instead
of inside core, one container per language. It holds any number of them, each
in its own environment, and homeCore places plugins on it when you install
them from the Catalog.

```sh
mkdir runtime-python-data
docker compose -f compose.runtime-python.yml up -d
# or, for Node.js plugins:
mkdir runtime-node-data
docker compose -f compose.runtime-node.yml up -d
```

1. In homeCore, Settings › Plugins › Plugin runtimes › **Add runtime** shows
   a connection key once. Open the broker to the network there if it asks.
2. Open `http://<runtime host>:8790`, paste the key and choose **Connect**. Or
   set `HC_RUNTIME_KEY` in the compose file before starting it.

The runtime can be on the same machine as the stack or a different one. It
reaches homeCore at the address saved with the key and the broker on 1883 of
the same host. The [runtime docs](https://homecore.io/docs/plugins/runtimes)
cover the settings, Reset login and Remove.

## ESPHome's Device Builder

ESPHome's own app, for your boards' YAML: it compiles it and installs it on
the boards. homeCore's ESPHome plugin reads it to add boards without copying
keys. Optional: a board can be added by its address and key instead.

```sh
# .env beside the compose file:
#   ESPHOME_USERNAME=admin
#   ESPHOME_PASSWORD=<a long random password>
mkdir esphome-config
docker compose -f compose.esphome.yml up -d
```

It needs a password: without one, anyone on the network could read every
board's keys and Wi-Fi password and flash them. Open `http://<host>:6052` and
sign in. On the ESPHome plugin's page in homeCore, give that address with the
same username and password.

**Flashing a new board over USB from the browser** needs HTTPS (Chrome offers
USB only to `https://` pages and `localhost`). homeCore's https proxy serves
it on port 6443, with the same certificate as the app. In the `.env` beside
`compose.yml`:

```sh
HC_PROXY_ROUTES=6443=127.0.0.1:6052
```

then `docker compose up -d` and open `https://<host>:6443`. See the
[ESPHome docs](https://homecore.io/docs/plugins/esphome#https-in-front-of-the-device-builder).
If you ran this file's old `https` profile, `docker rm -f esphome-https`
first: it holds port 6443.

## Troubleshooting

Both of these were real, and both point away from themselves — which is the only
reason they are worth a section.

### The app loads but can't reach homeCore

Core is healthy; it starts, serves and logs nothing wrong.

The containers landed on Docker's default `bridge` network, which has no name
resolution at all, so the app's server could not resolve `homecore` and every
call it passes to the API fails. `docker compose up` creates a per-project
network with embedded DNS and never shows this; a stack manager that hands the
file to the engine can skip that step.

**Fix:** use the `networks:` block at the bottom of `compose.yml`. If you pasted
an excerpt into a stack manager, paste the whole file.

### `cp: can't create '/homecore/config/homecore.toml/config.toml': Read-only file system`

A `homecore.toml` bind-mount that pointed at a file which only existed in a
clone. Deploy the same file without the repo and Docker helpfully created a
*directory* at that path, so core's seed copy had nowhere to land.

**Fix:** already gone — there is no config mount. Core 0.1.8 corrected the
image's own default, which is what the mount had been compensating for. If you
are carrying a local copy of an older compose file, delete the mount.

### Nothing answers on port 3000

The app is on 3001. Port 3000 was the old Flutter UI, which this stack no longer
runs (see [What used to be here](#what-used-to-be-here)). Check what is actually
published with `docker compose ps`.

### Discovery finds nothing

Expected on `compose.yml` for Hue, Sonos, WLED, Roku and Ecowitt — see [Which
compose file](#which-compose-file). Switch to `compose.host.yml`.

Ecowitt has a second option that needs no network change: set
`[ecowitt].gateway_ip` to the gateway's address and it polls over outbound HTTP
instead of discovering and receiving.

## Image tags

| Tag | Meaning |
|---|---|
| `:latest` | Most recent tagged release. What `compose.yml` tracks. |
| `:0.1.18` | A specific release, immutable. |
| `:dev` | The develop branch, built **on request** — run `release.yml` from the Actions tab or `gh workflow run release.yml --ref develop`. Mutable, and only as fresh as the last such run. |
| `:dev-<sha7>` | A specific develop build, immutable. Published by the same manual run. |

`hc-runtime-python` and `hc-runtime-node` are built from core's repository and
released with core, so their version tags are core's: the runtime image tagged
`0.1.110` is the one core v0.1.110 expects.

**The three components version independently and their numbers do not agree.**
core, the app and this repo are each tagged on their own cadence, so `hc-core`
and `hc-web-svelte` are routinely several releases apart. Do not read a shared
version into them. `git tag` here lists this repo's; the image tags above are
core's and the app's own.

To pin a whole stack, check this repo out at a tag and set both image versions
in the compose file explicitly, rather than relying on `:latest` or on the
numbers lining up.

## Releasing

Nothing here is part of anyone's build recipe any more, so **this repo does not
need tagging before core** — or at all, for a core release.

`images/Dockerfile.core` used to be that recipe: homeCore's `release.yml` checked
this repo out at the ref `docker_repo_ref` named and built the published
`hc-core` image from it, which is why this repo had to be tagged first. Since
this repo carries no version of its own, those tags were empty re-cuts existing
only to satisfy that pin. The recipe moved to `docker/Dockerfile.core` in
homeCore-io/homeCore on 2026-08-01, so it is versioned with the binary it wraps
and core's tag alone reproduces its image. Core releases up to v0.1.13 were
built the old way and still resolve the tags they used, so nothing historical
breaks.

The app builds its own image from the `Dockerfile` in its own repository
(homeCore-io/hc-web-svelte); nothing here is involved. Core works the same way.

## What used to be here

The **Flutter web UI** (`ghcr.io/homecore-io/hc-web`) was this stack's UI on
port 3000, and for a while ran beside the app for hand-built dashboard pages.
Core v0.1.94 removed the pages, themes and pictures it was built on, so it no
longer works with a current core and the stack runs the app alone, on 3001. If
your own compose file still has an `hc-web` service, delete it.

An **appliance image** (`homecore-appliance`) baked core and every plugin into
one container. It is retired — the stack above replaces it. Existing images
remain in GHCR, so anything still running one keeps working, but no new ones are
published.

There were also `Dockerfile.plugin` and a multi-host example running each plugin
as its own container. Plugins ship as signed registry artifacts now, so neither
had a consumer.

`images/` held `Dockerfile.core` and `entrypoint-core.sh`, the recipe for the
published core image, until 2026-08-01. They live in homeCore-io/homeCore under
`docker/` now — with the binary they wrap, rather than in a repo that had to be
tagged in lockstep to record which recipe built what.
