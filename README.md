# Segmented Home Network & SOC Lab

A hands-on cybersecurity infrastructure project that applies network segmentation, secure service delivery, security monitoring, and disaster-recovery planning to a working home environment.

**Latest operational checkpoint: December 30, 2026** — core services are operational; scoped validation and backup-integrity checks are complete. Recovery testing and further hardening remain in progress.

## Executive overview

I designed and implemented this lab to replace a flat home network with distinct trust zones, least-privilege access, and centralized security monitoring. The project supports both ordinary home use and real public-facing cybersecurity applications, while keeping personal data and infrastructure administration private.

| Workstream | Implementation |
|---|---|
| Network security | OPNsense firewall and routed VLAN policy; managed Omada switching and wireless |
| Virtual infrastructure | Proxmox with dedicated virtual machines for public applications, private file services, media, and SOC monitoring |
| Public applications | Personal portfolio and [CISA KEV prioritization dashboard](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard), published through separate outbound Cloudflare tunnels |
| Private applications | Nextcloud over approved LAN/VPN paths; Jellyfin provisioned but paused pending storage |
| Security operations | Wazuh SIEM, firewall and application logs, and a scoped Suricata IDS pilot |
| Resilience | Ordered VM startup, verified storage dependency, encrypted off-host interim backups |

## Architecture

```mermaid
flowchart LR
    Visitors["Public visitors"] --> Edge["Cloudflare HTTPS"]
    Edge --> Tunnel["Outbound tunnels"]
    Tunnel --> Public["Public applications"]
    Remote["Authorized remote client"] --> VPN["Dedicated VPN"]
    VPN --> Firewall["OPNsense firewall"]
    LAN["Segmented LAN / Wi-Fi"] --> Firewall
    Firewall --> Private["Private file service"]
    Firewall --> Media["Media services — paused"]
    Firewall --> SOC["Wazuh SOC"]
    Firewall -. "firewall / IDS telemetry" .-> SOC
    Public -. "application telemetry" .-> SOC
    subgraph Host["Proxmox — shared physical failure domain"]
      Public
      Private
      Media
      SOC
    end
    Host -. "encrypted interim backups" .-> Backup["Independent storage"]
```

The diagram is conceptual, not a live addressing or access inventory. The firewall controls routed paths; shared-host and same-zone traffic require their own controls. See the [logical architecture](docs/01_Network_Design/01_Final_Logical_Topology.md) and [trust-boundary design](docs/01_Network_Design/03_Firewall_Rule_Matrix.md).

## Validated outcomes

| Area | Evidence as of December 30 |
|---|---|
| Trust boundaries and VPN | Selected permitted and denied flows tested; approved private access verified. Remaining peer-isolation, media and independent WAN IPv6 checks are open. |
| Public service transport | HTTPS redirects and TLS 1.2/1.3 negotiation verified; edge hardening and certificate-validated origin transport remain under review. |
| SOC monitoring | Firewall, application, authentication and scoped IDS events reached Wazuh. Synthetic positive/negative controls passed; genuine feed correlation and broader onboarding remain open. |
| VM startup | Ordered automatic startup configured for operational guests and storage dependency verified; real host reboot recovery is untested. |
| Backups | Five encrypted off-host artifacts passed checksum, decryption and archive-readability checks. Full recovery and automated backups have not been demonstrated. |

The lab is an implemented, evidence-driven learning environment, not a claim of comprehensive security, high availability, or enterprise certification.

## Next priorities

1. Refresh interim backups and verify independent application/data and index recovery.
2. Perform isolated restores and a planned host restart; measure actual recovery.
3. Complete remaining segmentation and transport acceptance tests.
4. Extend telemetry, retention, failure alerting and IDS validation.
5. Establish independent automated backup storage; complete media and centralized network management when ready.

## Documentation

- [Latest progress and validation report](docs/00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) — detailed evidence, limitations and backlog
- [Architecture and project summary](docs/00_Project_Overview/01_Project_Summary.md)
- [Wazuh monitoring and detection validation](docs/04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md)
- [Hardening, backup and operations](docs/06_Hardening_Backup_and_Operations/01_Hardening_Backup_and_Operations.md)
- [Portfolio implementation case study](docs/07_Portfolio_Deliverables/03_Portfolio_Case_Study_Implementation_Milestone.md)
- [Complete documentation index](docs/README.md)

## Responsible disclosure and use

All testing described here is authorized and limited to my own lab or explicitly approved systems. Public records use role-based descriptions and summarized evidence; operational identifiers, internal addressing, credentials, configuration exports, original screenshots and recovery material are kept private. Dated records describe their own evidence cutoffs, not necessarily today's configuration.

[Publication and evidence guidelines](assets/screenshots/README.md) · [License](LICENSE)
