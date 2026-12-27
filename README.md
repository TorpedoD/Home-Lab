# Secure Home Lab

### Building a private, connected home infrastructure from hardware already available

I started this project because I wanted secure access to my home systems while I was away and a better way to make use of computers we already had. I had an old Mac sitting around, so I turned it into an Ubuntu server and built a home lab around it. The goal was to connect storage, applications, networking, and compute into a system I could expand over time.

Privacy and security shaped the design from the start. I wanted useful services to be accessible remotely while keeping their interfaces and administration protected. I also wanted a foundation for running AI locally and eventually integrating it with other services in my life.

I designed and set up the infrastructure myself, including the physical connections, operating systems, access controls, deployments, troubleshooting, and documentation. This page describes the current design and the reasoning behind it. The project is still evolving.

---

## At a glance

| Area | What I implemented | Why it is there |
| --- | --- | --- |
| Controller | Repurposed an old Mac as an Ubuntu server and deployed services with Docker Compose | Provides an always-on host using hardware already available |
| Private networking | Tailscale, scoped access policies, private HTTPS, and an optional exit node | Enables controlled remote access to services and home internet routing |
| Storage | NAS shares connected to the controller using NFS | Keeps large media libraries on dedicated storage |
| Local AI | Open WebUI on the controller connected to Ollama on a separate compute node | Uses available compute for private model inference |
| Household DNS | AdGuard Home connected to the existing router | Filters DNS requests while preserving the existing routing setup |
| Service operations | Homarr dashboard and Uptime Kuma monitoring | Brings services and availability information into one place |
| Power | UPS telemetry shared by the NAS through Network UPS Tools | Supports coordinated responses to a power outage |

## System architecture

```mermaid
flowchart TD
    Remote["Authorized remote devices"] --> Tailnet["Tailscale private access"]
    Tailnet --> Entry["Private service endpoints"]
    subgraph Controller["Ubuntu controller"]
      Entry --> Apps["Immich · Jellyfin · Homarr · Kuma"]
      Entry --> WebUI["Open WebUI"]
      DNS["AdGuard Home"]
    end
    Apps -->|"Media via NFS"| NAS["NAS storage"]
    WebUI -->|"Private AI connection"| AI["Ollama compute node"]
    Local["Home devices"] --> Router["Home router"]
    Router -->|"DNS queries"| DNS
    classDef access fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef app fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef3c7,stroke:#b45309,color:#451a03
    class Remote,Tailnet,Entry,Local,Router access
    class Apps,WebUI,DNS app
    class NAS,AI data
```

The existing router remains the network gateway and DHCP server. The controller hosts applications and provides private entry points. The NAS stores media and shares UPS status, while the compute node handles local AI inference.

I chose to separate these roles so the compute node can be used independently without taking the photo service offline. The controller still matters to the services it hosts, and its DNS service is currently a dependency for the household DNS path. Improving that resilience is part of the roadmap.

## 1. Controller and service deployment

I installed Ubuntu on an older Mac and configured it for continuous operation. This took extra attention because the computer was originally designed as a personal laptop. I then used Docker Compose to deploy and manage services on the controller.

| Decision | Implementation | Intent and trade-off |
| --- | --- | --- |
| Reuse an existing computer | Ubuntu on a repurposed Mac | Use available hardware and keep costs down while learning Linux administration |
| Keep roles separate | Controller, NAS, and AI compute have distinct jobs | Make services easier to understand and allow the compute node to be used independently |
| Use Compose | Services are defined and operated as container deployments | Make configuration and service management more structured |
| Maintain documentation | A private architecture and operations runbook records changes and tests | Keep track of dependencies, decisions, troubleshooting, and recovery work |

## 2. Private access and security

The main problem I wanted to solve was how to reach home services while away without leaving their interfaces openly accessible. I configured Tailscale to connect authorized devices to the home lab and used access policies to restrict access to services. Tailscale Serve provides private HTTPS entry points for applications whose backends are bound to the controller's loopback interface.

```mermaid
flowchart TD
    Remote["Remote device"] --> VPN["Tailscale authentication"]
    VPN --> Policy{"Access policy"}
    Policy -->|"Permitted"| HTTPS["Private HTTPS endpoint"]
    Policy -->|"Not permitted"| Denied["Access denied"]
    HTTPS --> Photos["Immich backend"]
    HTTPS --> Dashboard["Dashboard backend"]
    HTTPS --> AI["AI chat backend"]
    SSH["Administrator"] --> Keys["SSH public-key authentication"]
    Keys --> Host["Ubuntu controller"]
    Host --> Firewall["UFW and service bindings"]
    classDef access fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef protect fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    classDef service fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef denied fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class Remote,SSH access
    class VPN,Policy,HTTPS,Keys,Firewall protect
    class Photos,Dashboard,AI,Host service
    class Denied denied
```

This design gives services distinct private entry points and reduces direct exposure of their backend ports. Application accounts and permissions remain important alongside network access controls.

On the Ubuntu controller, I configured SSH public-key authentication, disabled SSH password authentication and root login, applied UFW rules with incoming traffic denied by default, and enabled unattended security updates. I also considered Docker's published ports separately, since container port publishing can interact differently with host firewall rules.

The controller can also act as a **Tailscale exit node**. A client can opt in to route internet traffic through the home connection. A tested client confirmed home IPv4 egress. IPv6 behavior, family-device routing, and the exact DNS path still need separate validation.

## 3. Storage and self-hosted media

I connected the NAS to the controller through NFS. This allows applications on the controller to use NAS storage while keeping the services and their media in distinct locations.

```mermaid
flowchart TD
    subgraph Controller["Controller"]
      Immich["Immich"]
      Jellyfin["Jellyfin"]
      DB[("Immich database")]
      Config[("Jellyfin configuration")]
      Immich --> DB
      Jellyfin --> Config
    end
    subgraph Storage["NAS shares"]
      Library[("Managed photo library")]
      Archive[("Photo archive")]
      Movies[("Media share")]
    end
    Immich -->|"NFS read and write"| Library
    Immich -->|"NFS read only"| Archive
    Jellyfin -->|"NFS read only"| Movies
    classDef app fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef3c7,stroke:#b45309,color:#451a03
    class Immich,Jellyfin app
    class DB,Config,Library,Archive,Movies data
```

| Service | Storage choice | Reasoning |
| --- | --- | --- |
| Immich | Writable managed library and separate read-only photo archive | Let Immich manage its own media while limiting writes to the existing archive |
| Immich database | Stored on the controller | Keep application database storage separate from the NAS media library |
| Jellyfin | Dedicated media share mounted read-only by the container, with local configuration and database | Give the media server access to source files while reducing its ability to change them |

Separate shares and mount permissions make it easier to understand what each service can access. Container mount settings are one part of the permission chain, and NAS-side permissions still need review.

A separate NAS volume holds a backup copy, but both volumes are in the same enclosure. Independent backups and tested recovery are still needed to address failures that could affect the whole device.

## 4. Local AI across machines

I wanted to run AI using compute we already had available and make that capability accessible through the rest of the lab. **Open WebUI** runs on the controller, while **Ollama** runs models on a separate compute node.

```mermaid
flowchart TD
    User["Authorized user"] --> UI["Open WebUI"]
    UI -->|"Private HTTPS"| Serve["Tailscale Serve"]
    subgraph Compute["AI compute node"]
      Serve --> Proxy["Caddy on loopback"]
      Proxy -->|"Host header adjusted"| Ollama["Ollama on loopback"]
      Ollama --> Models[("Local models")]
    end
    classDef access fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef app fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef data fill:#fef3c7,stroke:#b45309,color:#451a03
    class User,Serve access
    class UI,Proxy,Ollama app
    class Models data
```

Ollama listens locally on the compute node. A local Caddy proxy handles a host-header compatibility issue encountered when connecting through Tailscale Serve. The controller reaches that endpoint over private HTTPS. I tested the complete chat path and received a model response through Open WebUI.

This arrangement puts the interface alongside the other services and uses the separate machine for inference. It also gives me a starting point for future AI integrations. Availability across logout and reboot, and further access-denial tests, remain to be verified.

## 5. DNS filtering and service visibility

### AdGuard Home

I wanted network filtering without rebuilding the entire home network. I deployed **AdGuard Home** on the controller and kept the existing router responsible for routing and DHCP. The router forwards DNS queries to AdGuard, allowing connected devices to use filtering through the existing network setup. AdGuard's administration interface is accessed privately.

I tested normal and blocked lookups over UDP and TCP from a LAN client and confirmed router-forwarded requests in the AdGuard query log. Requests forwarded by the router can appear under the router's identity, which limits per-device visibility. The controller is also a single point of failure for this DNS path, so an independent filtered resolver is a future improvement.

### Homarr and Uptime Kuma

I set up **Homarr** as a central dashboard and integrated Immich and Jellyfin so the dashboard can show service information as well as links. **Uptime Kuma** provides availability checks and a status view.

During integration, containers initially could not resolve some private service hostnames. I configured targeted hostname mappings and tested connectivity to private HTTPS endpoints. These tests show whether an endpoint can be reached, though a successful connection alone does not prove that every application function is healthy. Notifications and infrastructure metrics are still planned.

## 6. UPS and power-loss design

Power protection was part of the infrastructure design because an unexpected outage can interrupt storage and running services. The UPS powers the NAS and network equipment. The NAS has the USB connection to the UPS and shares its status over the network using **Network UPS Tools**. The controller and compute node receive UPS information as clients.

```mermaid
flowchart TD
    UPS["UPS on battery"] -->|"USB telemetry"| NAS["NAS UPS server"]
    NAS -->|"Network status"| Clients["Controller and compute clients"]
    Clients --> Timer["Start outage timer"]
    Timer --> Returned{"Power restored before expiry?"}
    Returned -->|"Yes"| Cancel["Cancel timer"]
    Returned -->|"No"| Check["Recheck UPS status"]
    Check -->|"Still on battery"| Shutdown["Request client shutdown"]
    Check -->|"Online or status unavailable"| Skip["Skip early shutdown"]
    NAS -->|"Configured later"| Safe["NAS Safe Mode"]
    classDef power fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef process fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef result fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef caution fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class UPS,NAS power
    class Clients,Timer,Returned,Check process
    class Cancel,Skip result
    class Shutdown,Safe caution
```

| Design choice | Purpose |
| --- | --- |
| NAS connected to the UPS over USB | Gives the storage system direct access to UPS telemetry |
| NAS shares status over the network | Allows more than one machine to react to the same power event |
| Outage timer with cancellation on power restoration | Avoids triggering the early shutdown workflow for a brief interruption |
| Fresh UPS status check before early shutdown | Helps avoid a shutdown if utility power has already returned |
| NAS Safe Mode configured later than the early client timer | Intends to give dependent machines time to stop using storage |
| Low-battery handling | Provides a separate response path for critical power conditions |

I tested a brief real transition to battery and back and tested timer behavior. A sustained outage, actual shutdown ordering, low-battery behavior, and restart after power restoration remain unverified. The controller uses its own battery, and its condition makes runtime uncertain. The timings are configured values rather than a proven recovery guarantee.

## Verification and current limitations

| Area | Evidence so far | Remaining work |
| --- | --- | --- |
| Private access | Private service endpoints and SSH access configured | Continue reviewing effective policies and unauthorized access tests |
| Home VPN | Tested client confirmed home IPv4 egress | Validate IPv6, additional devices, and DNS behavior |
| Local AI | End-to-end chat produced a model response | Check recovery after logout and reboot, and expand access testing |
| DNS filtering | LAN UDP and TCP lookups and router forwarding verified | Improve DNS resilience and confirm behavior across clients |
| Monitoring | Service monitoring and dashboard integrations configured | Add notifications and deeper metrics |
| UPS | Brief real power transition and timer behavior tested | Test sustained outage, shutdown, low battery, and recovery |
| Backups | Separate NAS backup volume in use | Improve independent backup coverage and test restoration |

These checks reflect what was observed during setup. The lab is a work in progress, so the architecture and tests will continue to change.

## Roadmap

- Add Grafana and infrastructure metrics for a clearer view of system health.
- Improve independent backup coverage and validate restoration.
- Complete supervised UPS outage and recovery testing.
- Review access policies, service recovery, DNS resilience, and remaining public exposure.
- Explore distributed computing and deeper AI integration across available machines.

## Technologies

**Infrastructure** — Ubuntu, Docker Compose, NAS, NFS  
**Security and networking** — Tailscale, Tailscale Serve, SSH, UFW, HTTPS, AdGuard Home  
**Services** — Immich, Jellyfin, Homarr, Uptime Kuma, Open WebUI, Ollama, Caddy  
**Power and operations** — Network UPS Tools, system documentation, monitoring, recovery planning
