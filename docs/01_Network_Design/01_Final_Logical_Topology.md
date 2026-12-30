# Logical topology and trust boundaries

**Deployment checkpoint:** December 30, 2026

The diagram is a role-based representation of the lab architecture. It deliberately omits actual addressing, VLAN identifiers, appliance interfaces, host identifiers, and precise firewall exceptions. It shows intended trust boundaries and selected verified paths, not a live map of every allowed connection.

```mermaid
flowchart TD
    Visitors[Public web visitors] --> Edge[Cloudflare HTTPS edge]
    Edge <--> Connector[Site-specific outbound tunnel connections]
    Remote[Authorized remote client] --> VPN[Dedicated private-service VPN]
    WAN[Internet] --> FW[OPNsense routed firewall]
    VPN --> FW
    FW --- Switch[Managed switch and wireless access point]
    Switch --- Admin[Approved administration]
    Switch --- Clients[Trusted, Media, IoT and Guest zones]
    Switch --- Virt[Proxmox · VLAN-aware virtual bridge]
    Virt --- Public[Public projects · portfolio and KEV]
    Virt --- Private[Private file service · Nextcloud]
    Virt --- SOC[SOC · Wazuh]
    Virt -.- Media[Media service · Jellyfin paused]
    Public -. establishes outbound tunnels .-> Connector
    FW -. scoped log forwarding .-> SOC
    Public -. scoped telemetry .-> SOC
```

The firewall provides default-deny policy between routed VLANs. The switch and access point maintain wired and wireless separation; the hypervisor uses VLAN-aware guest placement rather than routing traffic between networks. The four persistent application VMs share one physical failure domain. Omada Controller adoption remains planned, and media services are intentionally paused pending NAS storage.

| Zone | Purpose and current status | Intended boundary |
|---|---|---|
| Management | Firewall, switching, wireless and virtualization administration; Controller planned | Approved administrators only |
| Public projects | Portfolio and CISA KEV application, separate local origins and outbound tunnel connectors | Visitors reach public applications through Cloudflare |
| Private file service | Nextcloud application, database and cache | Permitted local clients and dedicated private-service VPN |
| Private media services | Jellyfin installed; VM paused | Approved local media clients; remote streaming is a separate design decision |
| SOC | Wazuh manager, indexer and dashboard | Restricted administration and scoped source ingestion |
| Client networks | Separate Trusted, Media, IoT and Guest roles | Least privilege and default-deny lateral policy |
| Attack Lab and unused ports | Reserved testing zone and unrouted parking | No unintended production reachability |

## Validated paths and evidence limits

| Path | Recorded result | Remaining boundary |
|---|---|---|
| Public web | Public sites returned HTTPS responses, HTTP redirected to HTTPS, and TLS 1.2/1.3 negotiated in the December follow-up | The connector-to-origin HTTP hop is not end-to-end HTTPS; origin certificate validation and HSTS require follow-up |
| Private files | Trusted-client HTTPS and dedicated VPN access succeeded, including connected/disconnected checks; selected unrelated paths denied | Complete VPN and peer-isolation acceptance remains open |
| Administration | Approved workstation reached tested infrastructure and SOC interfaces; tested non-administrative client could not | Broader route inventory and stale-exception review remain open |
| Telemetry | Scoped public-project log ingestion, OPNsense firewall logs and alert-only IoT Suricata events reached Wazuh | Additional approved source onboarding and first genuine feed-event correlation remain open |
| Media | Private setup and administrator login were previously verified | Media VM paused; playback, allowed and denied runtime paths remain deferred |
| Default deny | Selected private/public and wireless-zone paths were blocked or inaccessible, with firewall telemetry for some tests | Unmatched negative tests do not establish enforcement; independent external IPv6 validation remains open |

Traffic inside a VLAN or a VM-local container network may not traverse the routed firewall. Application authentication, host/container controls, switch/AP protections and peer-isolation testing remain important. The Suricata pilot is alert-only IDS, not IPS or full east-west visibility. Separate handling of externally managed devices remains under review.

See the [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md), [Firewall policy matrix](03_Firewall_Rule_Matrix.md), and [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md). Earlier deployment chronology is recorded in the [December 9](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) and [December 17](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) checkpoints.
