# Run dlna-server with Docker

## Add your media first

The container reads media from a folder on your computer that Docker mounts at
`/media`. The Compose file uses `./media` beside `compose.yaml` and mounts it
read-only; it does not copy your files into the image. Create that folder in
the project directory and put your videos, music or playlists there before
starting the server:

```bash
mkdir -p media
cp /path/to/video.mp4 media/
```

In PowerShell, the same setup looks like this:

```powershell
New-Item -ItemType Directory -Force media
Copy-Item 'C:\path\to\video.mp4' media\
```

Because the container starts with `--source /media`, it shares the mounted
folder. If your media is somewhere else, either copy it into `./media` or
change the `./media:/media:ro` mount in `compose.yaml` to point to that host
folder. The `:ro` keeps the server from changing your media files.

## Published images

The current multi-architecture image is available from [Docker Hub](https://hub.docker.com/r/14ag/dlna-server)
and [GitHub Container Registry](https://github.com/14ag/dlna-server/pkgs/container/dlna-server).
Both registries provide the `latest` tag for Linux AMD64 and ARM64. Compose
uses GHCR by default. To use the Docker Hub image, set `DLNA_IMAGE` before
starting Compose:

```bash
DLNA_IMAGE=docker.io/14ag/dlna-server:latest docker compose up -d
```

In PowerShell, use:

```powershell
$env:DLNA_IMAGE = 'docker.io/14ag/dlna-server:latest'
docker compose up -d
Remove-Item Env:DLNA_IMAGE
```

## Important networking note

DLNA discovery uses SSDP multicast on UDP port `1900`, and the server also
advertises an HTTP address that the player must be able to reach. On Linux,
Docker host networking gives the container the host network namespace, which
lets it use the host's LAN interfaces directly. The Compose file already uses
`network_mode: host`; do not add `ports:` or switch to Docker's default bridge
network for normal LAN discovery. Host mode ignores port mappings.

Docker Desktop's host-network feature is different from Linux host networking.
It requires Docker Desktop 4.34 or later, an enabled setting, and a signed-in
Docker account. It supports TCP and UDP at Layer 4, but does not provide the
same access to lower-level network protocols as Linux host mode. SSDP multicast
discovery is therefore not guaranteed through Docker Desktop, even if the
container starts and its HTTP health check passes. For reliable VLC, TV or
player discovery, run the image on a Linux host on the same LAN. See Docker's
[host networking documentation](https://docs.docker.com/engine/network/drivers/host/)
for current platform details.

## Requirements

For a Linux host, install Docker Engine and the Docker Compose v2 plugin using
the instructions for your distribution. For Windows or macOS, install Docker
Desktop and use Linux containers. The first image build needs internet access
to download Debian packages and compile the server; allow at least 2 GB of RAM
for that build.

Check that both Docker and Compose are available:

```bash
docker version
docker compose version
```

On Docker Desktop, enable **Settings > Resources > Network > Enable host
networking** if the feature is available. The setting requires Docker Desktop
4.34 or later. This can make the container's HTTP port accessible on the host,
but it does not make SSDP multicast discovery as reliable as it is on Linux.

## Start the server

From the directory containing `compose.yaml`, build the image and start the
container:

```bash
docker compose up -d --build
```

Check the service and its health check:

```bash
docker compose ps
docker inspect --format '{{.State.Health.Status}}' dlna-server
curl -fsS http://127.0.0.1:8200/description.xml
```

The health check confirms that the server's HTTP description is available
inside the container. It does not test whether SSDP multicast reaches another
device. While the server is running, open `http://127.0.0.1:8200/browse` in a
browser on the host to browse the shared folders and open supported media. On
another device, use the host's LAN address instead of `127.0.0.1`, provided
the host networking setup allows that connection. Docker Desktop may not
expose this address as expected; see the networking note above.

On Windows PowerShell, you can check the HTTP response with:

```powershell
Invoke-WebRequest http://127.0.0.1:8200/description.xml
```

To follow the server log, run `docker compose logs -f`. Stop the service with
`docker compose down`. The settings volume remains in place; `docker compose
down -v` also deletes it.

## Settings and saved data

The named volume `dlna-config` stores settings under `/config`, including
`/config/dlna-server/config.ini`. To edit that file on your computer, copy it
out, make your changes, copy it back, and restart the service:

```bash
docker compose cp dlna-server:/config/dlna-server/config.ini ./config.ini
# Edit ./config.ini
docker compose cp ./config.ini dlna-server:/config/dlna-server/config.ini
docker compose restart
```

For example, you can set a player-friendly name and ask the server to watch
the mounted media folder for changes:

```ini
[Settings]
ServerName=Living-room media
Port=8200
BackgroundScanEnabled=1
DebugLog=1
```

`ServerName` is what players display. `BackgroundScanEnabled=1` asks the
server to notice changes in watched local folders, while `DebugLog=1` writes
troubleshooting details to `/config/dlna-server/debug.log`. The HTTP port is
read when the server starts. If you change it, update the image health check
or override the health check in `compose.yaml` as well.

The Compose command passes `--source /media`, so the mounted folder replaces
the media sources saved in `config.ini` for this run. If you want to use the
sources from the config file instead, remove the `command` entry from
`compose.yaml`. To share additional folders, add a read-only volume mount and
include each mounted path in the command or in the saved settings.

## Choose a network adapter when needed

If the host has several adapters, the server might advertise an address that
your player cannot reach. This can happen with VPN, virtual-machine, NAT,
Tailscale or host-only adapters. On Linux, list the host adapters with:

```bash
ip -br addr
```

Set `NetworkInterfaceAllowList` in `config.ini` to an adapter name that has
the player's LAN address, then restart the container. The value is a
comma-separated list and matches part of an adapter name. Leave it empty for
automatic selection. For example:

```ini
NetworkInterfaceAllowList=eno1
```

If a media URL advertises an address such as `10.0.2.15`, `172.17.0.1` or a
Tailscale `100.x` address that the player cannot route to, check the selected
adapter and the host's network setup. Directly opening the server URL from the
player can confirm whether HTTP is reachable, but it does not test multicast
discovery.

## Check file access

The image runs as UID and GID `1000`, named `dlna`. Since the media mount is
read-only, the files only need to be readable by that user and their
directories need to allow traversal. On Linux, check their numeric ownership
and permissions with:

```bash
ls -ln media
```

You do not need to change ownership when the permissions already let UID 1000
read the files. If they do not, grant the container user suitable read and
directory access while keeping your host's access policy in mind. A bind mount
used for `/config` must also be writable by UID 1000; the named volume in the
Compose file is set up for the container.

## Verify playback from another device

First check that the description page opens on the host:

```bash
curl -fsS http://127.0.0.1:8200/description.xml
```

Then, from a computer on the same LAN, try the host's LAN address:

```bash
curl -fsS http://<server-lan-ip>:8200/description.xml
```

If HTTP works, open VLC and choose **View > Playlist > Local Network >
Universal Plug'n'Play**. Select the server and browse its media. Finding the
server in VLC also depends on SSDP multicast reaching the player, which may
not work through Docker Desktop or a bridged virtual network.

To check a media item directly, send a byte-range request from another
computer:

```bash
curl -v -r 0-1023 -o /dev/null http://<server-lan-ip>:8200/media/<id>.mp4
```

A `200` or `206` response means the server returned the file bytes. A `403`
usually means the client is blocked by the IP whitelist; a `404` means the
item is missing or not readable. A timeout usually means the client cannot
reach the advertised address.

## Add media after startup

Copy new files into the mounted host folder. With
`BackgroundScanEnabled=1`, the server watches for additions and removals. If
folder watching is off, restart the container to rescan:

```bash
docker compose restart
```

VLC can keep a cached folder listing even after a rescan. Reopen the server
in VLC or restart VLC if new files do not appear.

## Virtual machines and cloud hosts

For a Linux virtual machine, use a bridged adapter so the VM and player share
the same LAN. NAT usually blocks the multicast traffic that DLNA discovery
needs. If the VM has several adapters, set `NetworkInterfaceAllowList` to its
bridged adapter. Testing only inside the VM does not prove that a TV or phone
on the physical LAN can discover it; test from another device as well. Wi-Fi
client isolation on the access point can also block discovery between devices.

Most cloud virtual networks do not forward SSDP multicast between an instance
and home-network players. Direct HTTP may work if the cloud firewall allows
TCP port `8200`, but that does not make a server discoverable to a TV on a
different network. Run the container on the player's LAN or use a network
configuration that carries multicast.

## Run without Compose

You can run the image directly if you create the config volume and mount your
media folder yourself:

```bash
docker volume create dlna-config
docker run -d --name dlna-server \
  --network host \
  --restart unless-stopped \
  --read-only \
  --tmpfs /tmp:size=16m,mode=1777 \
  --security-opt no-new-privileges:true \
  -e XDG_CONFIG_HOME=/config \
  -v dlna-config:/config \
  -v "$PWD/media:/media:ro" \
  ghcr.io/14ag/dlna-server:latest --source /media
```

The image entrypoint runs `/usr/bin/tini -- dlna-server --foreground`.
Arguments after the image name are added to that command. `tini` forwards the
stop signal and reaps child processes, while `--foreground` keeps the server
in the foreground so Docker can track its lifetime. The image already
includes `--foreground`; do not replace it with `--debug`.

## Build and upgrade the image

To build the image from the current checkout, run:

```bash
docker build -t dlna-server .
```

The Dockerfile's `DLNA_VERSION` build argument sets the version reported by
the binary and image metadata. For a release build, pass the release version
as `--build-arg DLNA_VERSION=<version>`.

BuildKit can also create an image for both common Linux architectures. This
exports an OCI image archive that you can inspect or load with a compatible
image store:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag dlna-server:local \
  --output type=oci,dest=dlna-server.oci.tar \
  .
```

The build may use emulation for the architecture that does not match your
machine, so it can take longer than a single-platform build. See Docker's
[multi-platform build guide](https://docs.docker.com/build/building/multi-platform/)
for the available builder options.

To upgrade a Compose deployment using the published image, pull the latest
image and recreate the service:

```bash
docker compose pull
docker compose up -d
```

If you are using a local build, rebuild with `docker compose build --pull`
before starting the service again. The `dlna-config` volume remains in place
when the container is replaced.

## Reproduce the Docker smoke check

The Docker GitHub workflow builds the image, starts a container with host
networking and a temporary media folder, checks `/description.xml`, then stops
the container and checks that it exits cleanly. You can run the same smoke
check locally with the workflow file's commands in
`.github/workflows/docker.yml`. On Windows or macOS, Docker Desktop must be
running; on Windows, the workflow's Linux host-network behavior is not a test
of LAN multicast support through Docker Desktop.

The workflow also builds Linux `amd64` and `arm64` images for publication to
GitHub Container Registry on a push to `main`. A local multi-platform build
can verify both targets without publishing an image; the OCI archive command
above does that. The registry login and publish step still require the
GitHub Actions credentials and is not part of a local smoke test.

## Security

The image runs as the non-root `dlna` user. Compose makes its root filesystem
read-only, gives it a small writable `/tmp`, and enables `no-new-privileges`.
The media folder is mounted read-only, while settings are kept in a separate
named volume. The runtime image does not include an SSH server or the build
toolchain.

## Troubleshooting

| What you see | Likely reason | What to check |
|---|---|---|
| Docker reports permission denied for `docker.sock` | Your Linux account cannot access the Docker daemon | Add the account to the Docker group or use your distribution's supported access method, then start a new login session. |
| VLC lists only some of the expected files | The media is outside the mounted `./media` folder, or the server user cannot read it | Check the Compose bind mount and the host file permissions. |
| New files appear only after restarting | Folder watching is disabled or the mounted filesystem does not report changes | Enable `BackgroundScanEnabled=1`; if that does not help, restart the container to rescan. |
| Files appear but fail during playback | The player cannot reach the advertised address, or the media is unreadable | Check the player-facing URL, the selected adapter and file permissions. |
| A resource URL contains `10.0.2.x` or `172.17.0.x` | The server selected a NAT or container adapter | Pin `NetworkInterfaceAllowList` to the reachable LAN adapter and restart. |
| The server responds to HTTP but VLC cannot find it | SSDP multicast is blocked by the virtual network, access point or host firewall | Test on Linux host networking, check UDP `1900`, and confirm that both devices are on the same LAN without client isolation. |
| The container exits soon after starting | The entrypoint no longer keeps the server in the foreground, or startup failed | Check `docker compose logs`; the entrypoint must include `--foreground`. |

For more detail, check the container state, health and recent logs:

```bash
docker compose ps
docker inspect --format '{{.State.Health.Status}}' dlna-server
docker compose logs --tail=200
```

The health check requests `http://127.0.0.1:8200/description.xml` from inside
the container. If you change the HTTP port, update that check too.
