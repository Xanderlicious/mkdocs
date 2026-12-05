# Overview

A high-level summary of my homelab — the hardware, networking, and services that make it up.  Each section links to its own dedicated page for the full details.

<iframe src="https://infrastructure.xmsystems.co.uk" style="width:100%; height:600px; border:none; border-radius:4px;" title="Infrastructure Diagram" loading="lazy"></iframe>

[Open in full screen :octicons-link-external-16:](https://infrastructure.xmsystems.co.uk){ .md-button }

---

## Network

### Internet

![cityfibre-logo](images/cityfibretransparent.png)

Symmetrical gigabit FTTP provided by **Zen**, delivered over the **CityFibre** full fibre network.  The ONT connects directly to the WAN port of the Unifi UDM Pro SE with a PPPoE connection.

### Routing & Switching

- [**Unifi UDM Pro SE**](https://docs.xmsystems.co.uk/Unifi%20UDM%20Pro%20SE/) — router, firewall, and built-in network controller.  Manages the entire `10.36.100.0/24` LAN subnet and handles port-forwarding for external-facing services.
- [**Unifi USW-Lite-16-PoE**](https://docs.xmsystems.co.uk/Unifi%20USW-Lite-16-PoE/) — two 16-port PoE switches, one upstairs and one downstairs, providing wired connectivity and powering the access points.
- [**Unifi US-48**](https://docs.xmsystems.co.uk/Unifi%20US-48/) — 48-port gigabit switch (non-PoE) with 2 x 10Gb SFP+ and 2 x 1Gb SFP ports.

### Wi-Fi

Two [Unifi access points](https://docs.xmsystems.co.uk/Unifi%20Access%20Points/) provide full house coverage with seamless roaming:

- **Unifi U6 Enterprise** — WiFi 6 on 2.4 GHz, 5 GHz and 6 GHz
- **Unifi U7 Pro XG** — WiFi 7 on 2.4 GHz, 5 GHz and 6 GHz (10GbE-capable, currently on a 1Gb uplink)

### DNS & Ad-blocking

![pihole-logo](images/pihole.png)

Two Raspberry Pis and a Dockerised instance on Phobos act as DNS resolvers. All three run **Pi-Hole** for ad-blocking, paired with [**Unbound**](https://docs.xmsystems.co.uk/unbound/) as a local recursive DNS resolver:

| Device | Host | Role |
| --- | --- | --- |
| [NCC-1702](https://docs.xmsystems.co.uk/NCC-1702/) | Raspberry Pi 4 | Primary DNS |
| [NCC-1703](https://docs.xmsystems.co.uk/NCC-1703/) | Raspberry Pi 3 | Secondary DNS |
| [NCC-1704](https://docs.xmsystems.co.uk/NCC-1704/) | Docker (Phobos) | Tertiary DNS |

All three instances are kept in sync using [Nebula-Sync](https://docs.xmsystems.co.uk/nebula-sync/).

### VPN

The primary Pi (NCC-1702) also runs [PiVPN](https://www.pivpn.io/) using the **WireGuard** protocol, providing secure remote access to internal-only services from outside the network.

---

## Servers

### Titan

[Titan](https://docs.xmsystems.co.uk/titan/) is the primary server and home to the majority of services and media storage.

- Intel i5-12600 · 64 GB DDR4 RAM
- Nvidia Quadro RTX 4000 (hardware transcoding)
- ~32 TB usable storage via RAID6 (6 × 8 TB SAS) + 4 TB Ironwolf
- Runs [Traefik](https://docs.xmsystems.co.uk/traefik/) as the reverse proxy for the entire lab
- **OS:** Debian 13 (Trixie)

### Phobos

[Phobos](https://docs.xmsystems.co.uk/phobos/) is a NAS-focused secondary server in a Jonsbo N4 case.

- Intel i5-10400 · 32 GB DDR4 RAM
- Nvidia RTX 4000 SFF Ada Generation
- 4 × 8 TB + 1 × 4 TB WD Red drives
- Hosts services that don't need to live on Titan (NCC-1704, Uptime-Kuma, MotionEye)
- **OS:** Debian 13 (Trixie)

### Tethys

[Tethys](https://docs.xmsystems.co.uk/tethys/) is a dedicated monitoring host — a repurposed HP 280 G2 SFF desktop.

- Intel i5-6500 · 16 GB RAM
- Runs [Grafana, Prometheus](https://docs.xmsystems.co.uk/grafana%20%26%20prometheus/) and Unpoller
- **OS:** Debian 13 (Trixie)

---

## Applications

![docker-logo](images/docker.png)

Every service runs in **Docker**, managed with Docker Compose.  Titan, Phobos, and Tethys each have their own Docker networks with static IP addressing per container.

Services are exposed via [Traefik](https://docs.xmsystems.co.uk/traefik/) with valid SSL certificates issued by Let's Encrypt through a Cloudflare DNS challenge.  Internal and external services are separated across different entry points.

Key applications include:

| Category | Applications |
| ---------- | ------------- |
| Media | Plex, Jellyfin, Sonarr, Radarr, Lidarr, SABnzbd, Navidrome, Podgrab, Tautulli, Tracearr, Seerr |
| Infrastructure | Traefik, Portainer, Homepage, Dozzle, Fail2Ban |
| Monitoring | Grafana, Prometheus, Unpoller, Uptime-Kuma |
| Home | Home Assistant, MotionEye |
| Networking | Pi-Hole, Unbound, Nebula-Sync, Apache Guacamole |
| Data | MySQL (Titan, Phobos & Tethys), phpMyAdmin, IPAM |
| Publishing | Ghost |

---

## Future Plans

- Add a Unifi enterprise PoE switch — likely timed with a house move or extension
- Deploy additional hardware that is currently waiting in the wings

I'll be documenting the whole thing on the [blog](https://blog.xmsystems.co.uk) as it happens.
