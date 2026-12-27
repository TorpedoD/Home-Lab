# Secure Home Lab

A personal infrastructure project for privately accessing home services, running local AI, and learning practical security and systems administration. I built the lab using hardware already available at home, including an old Mac repurposed as an Ubuntu server. The project is ongoing.

## Architecture

```mermaid
flowchart TD
    Users["Authorized devices"] --> VPN["Tailscale private network"]
    VPN --> Controller["Ubuntu controller"]
    VPN --> Compute["AI compute node"]
    Controller --> Apps["Self-hosted applications"]
    Apps --> Storage["NAS storage"]
    Apps --> Compute
    Router["Home router"] --> DNS["AdGuard Home DNS"]
    DNS --> Controller
    UPS["UPS"] --> Storage
    Storage --> Monitor["UPS monitoring"]
    Monitor --> Controller
```

The controller hosts application services and provides private access to them. The NAS stores application media, while a separate compute node runs local AI models. The home router remains the network gateway and forwards DNS requests to AdGuard Home. UPS monitoring supports an automated controller shutdown workflow during a power outage.

## What I built

- **Ubuntu controller** — Installed and configured Linux on an older Mac, adapting consumer hardware for continuous server use. Applied unattended security updates and documented the setup.
- **Private remote access** — Configured Tailscale, scoped access policies, private HTTPS endpoints, and SSH key authentication to reach services remotely while limiting public exposure. A Tailscale exit node provides a route through the home connection, with IPv4 egress verified for a tested client.
- **System hardening** — Configured UFW firewall rules and disabled SSH password authentication and root login. Services use restricted interfaces and access controls where configured.
- **Storage and photos** — Connected NAS storage through NFS and deployed Immich for self-hosted photo management. Media is stored on the NAS and application components run on the controller.
- **Local AI** — Connected Open WebUI to Ollama running on a separate compute node, providing a private interface for locally hosted models and making use of available computing hardware.
- **Network filtering** — Deployed AdGuard Home for DNS filtering. Tested normal and blocked DNS queries from a LAN client and confirmed that the home router forwards queries to it.
- **Dashboard and monitoring** — Set up Homarr as a central service dashboard, Uptime Kuma for availability monitoring, and Jellyfin for media access. Integrated Immich and Jellyfin with the dashboard.
- **Power monitoring** — Configured Network UPS Tools to monitor UPS status and trigger a controller shutdown workflow. Full outage and recovery testing remains planned.

Docker Compose manages containerized services, and the architecture and operational procedures are maintained in a private runbook. I designed, configured, and troubleshoot the infrastructure myself.

## Why I built it

I wanted secure access to home systems while away, greater control over personal data, and a way to run useful services and AI models on hardware already available at home. Connecting these systems also creates a foundation for future automation and service integration.

## Next steps

- Add Grafana and infrastructure metrics for better visibility.
- Improve backup coverage and validate restoration and recovery procedures.
- Complete UPS outage and recovery testing.
- Explore distributed computing and further AI integration across available machines.

## Technologies

Ubuntu · Docker Compose · Tailscale · SSH · UFW · NFS · Immich · Ollama · Open WebUI · AdGuard Home · Homarr · Uptime Kuma · Jellyfin · Network UPS Tools
