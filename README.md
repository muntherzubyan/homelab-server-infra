# Self-Hosted Home Server Infrastructure (`munzcloud.site`)

Dockerized personal cloud, media, and automation server running on Debian Trixie (`192.168.100.60`), exposed securely via Cloudflare Tunnel (`cloudflared`) with Tailscale (`100.70.247.18`) as private mesh VPN fallback.

## Architecture & Services

| Service | Purpose | Public Subdomain | Internal Port |
| :--- | :--- | :--- | :--- |
| **Nextcloud** | File sync & cloud drive | [nextcloud.munzcloud.site](https://nextcloud.munzcloud.site) | `8080` |
| **Immich** | Automated mobile photo/video backup | [immich.munzcloud.site](https://immich.munzcloud.site) | `2283` |
| **Jellyfin** | Self-hosted media streaming server | [jellyfin.munzcloud.site](https://jellyfin.munzcloud.site) | `8096` |
| **AIOStreams** | Stremio addon aggregator | [stream.munzcloud.site](https://stream.munzcloud.site) | `3000` |
| **Slskd** | Soulseek client for FLAC audio | [slskd.munzcloud.site](https://slskd.munzcloud.site) | `5030` |
| **n8n** | Workflow automation & webhooks | [n8n.munzcloud.site](https://n8n.munzcloud.site) | `5678` |
| **VS Code Server** | Browser-based IDE (code-server) | [code.munzcloud.site](https://code.munzcloud.site) | `8443` |
| **Portainer** | Docker container management UI | [portainer.munzcloud.site](https://portainer.munzcloud.site) | `9000` |
| **SSH** | Remote shell via Cloudflare Access | `ssh.munzcloud.site` | `22` |
| **Nginx Proxy Manager** | Local reverse proxy (LAN only) | [192.168.100.60:81](http://192.168.100.60:81) | `80/81/443` |

## Networking & Security
- **Zero Open Router Ports:** Bypasses residential ISP port 80/443 blocks using an outbound `cloudflared` systemd service.
- **Firewall:** UFW enabled (`22`, `80`, `443`, `81`, `50300` allowed).
- **Mesh VPN:** Tailscale configured for direct peer-to-peer LAN/WAN fallback.

## Setup
1. Copy `.env.example` to `.env` and populate strong passwords and keys.
2. Deploy containers: `docker compose up -d`
3. Configure `/etc/cloudflared/config.yml` from `cloudflared/config.example.yml` and enable the service: `sudo systemctl enable --now cloudflared`

## Notes
  **Built with AI ("Vibe Coded"):** This entire infrastructure stack—from initial Debian server provisioning and Docker Compose orchestration to Cloudflare Tunnel ingress routing and troubleshooting—was designed, debugged, and documented iteratively through AI-assisted workflows.
