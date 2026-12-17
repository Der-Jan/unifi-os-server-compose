# UniFi OS Server with Docker Compose and Traefik

This Compose setup runs [Lemker's UniFi OS Server v2.0.0](https://github.com/lemker/unifi-os-server/releases/tag/v2.0.0) with its bundled databases. It uses a private, writable cgroup namespace for systemd and drops NET_ADMIN.

## Requirements

- A Linux host with cgroup v2 and Docker Engine supporting `writable-cgroups=true`. Tested with Docker 29.10.1 and the systemd cgroup driver.
- Docker Compose v2 or later.
- Traefik with the Docker provider and an existing external network shared with this container. Configure Traefik to trust the HTTPS backend certificate on port 443.
- A DNS record pointing your console hostname to Traefik.

## Start

Copy the example and edit the values before starting.

```sh
cp .env.example .env
```

Set `UNIFI_HOSTNAME` to your console hostname and `TRAEFIK_NETWORK` to the external network name. Set `DEVICE_BIND_IP` to an IPv4 address assigned to the host. Set `UOS_SYSTEM_IP` to the address UniFi devices can reach. On a typical LAN these addresses match.

```sh
docker compose config -q
docker compose up -d
docker compose ps
```

Open the configured hostname over HTTPS to finish setup. The first boot can take several minutes. Only Traefik exposes the web interface.

## Device ports

| Host | Container | Purpose |
| --- | --- | --- |
| 8080/tcp | 8080/tcp | Inform |
| 3478/udp | 3478/udp | STUN |
| 10001/udp | 10002/udp | Discovery relay |
| 6789/tcp | 6789/tcp | Speed test |
| 28082/tcp | 28082/tcp | Device support files |

## Data and migration

Bind mounts under `./docker/uos6/` persist application data, logs and RabbitMQ certificates. Keep local customizations in `compose.override.yaml`.

Before moving from a standalone Network Server, download a Network backup (`.unf`). Stop the old instance before reusing its ports. Complete setup and restore the backup in Network. Keep the old data intact until the devices reconnect. See [Ubiquiti's migration guide](https://help.ui.com/hc/en-us/articles/360008976393-Backups-and-Migration-in-UniFi).
