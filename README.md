# Segmented Home Network and SOC Monitoring Lab

![Project status](https://img.shields.io/badge/status-Proxmox%20%7C%20public%20sites%20%7C%20private%20services-2563eb)
![Focus](https://img.shields.io/badge/focus-network%20security%20%7C%20SOC-0f172a)

> **December 9, 2026:** Proxmox is running on the NucBox. The portfolio and CISA KEV dashboard moved to VLAN 81, and Nextcloud passed private LAN and VPN access checks on VLAN 80. Jellyfin was initialized on VLAN 30 and its admin login was tested from ParrotOS. VM 102 is stopped pending NAS storage for the media library. See the [deployment checkpoint](docs/00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) for results and remaining work.

## Project summary

![Planned four-VM NucBox topology](assets/diagrams/logical_topology_final.png)

This project uses a segmented home network for public cybersecurity portfolio services and private home services, with SOC monitoring planned. OPNsense routes and filters traffic between VLANs. The Omada switch and access point carry the wired and wireless zones. Proxmox on the NucBox uses a VLAN-aware bridge, with three of the four planned persistent VMs created.

| NucBox VM | Workloads | VLAN | Status and access |
|---|---|---:|---|
| **Public Projects · VM 100** | CISA KEV dashboard, personal portfolio, NGINX, Cloudflare Tunnel connectors | **81** Public-project DMZ | Deployed. Each site uses its own outbound tunnel. |
| **Nextcloud · VM 101** | Nextcloud, MariaDB, Redis, and Caddy | **80** Nextcloud app zone | Deployed. HTTPS from Trusted and through the dedicated Nextcloud VPN. |
| **Media/internal services · VM 102** | Jellyfin | **30** Servers | Initial private login tested. VM stopped and media library empty pending NAS storage. |
| **SOC** | Wazuh manager, indexer, and dashboard | **70** SOC | Planned. Restricted dashboard and log ingestion. |

Docker Compose runs inside the deployed Linux VMs. Proxmox management stays on VLAN 10. The Omada Controller is planned in a separate management container on VLAN 10, pending capacity validation. Temporary Attack Lab systems are outside the four persistent VM roles. AdGuard DNS, Uptime Kuma, CrowdSec/Fail2Ban-style controls, and additional sensing are later candidates that require separate placement and capacity decisions.

The owner-provided NucBox specifications are an Intel Core i9-13900HK, 32 GB DDR5 RAM, and a 1 TB SSD. Usable storage and headroom for the remaining workloads still need measurement.

## Network and trust boundaries

| VLAN | Zone | Planned purpose |
|---:|---|---|
| 10 | Management | OPNsense, Omada switch/AP, NucBox hypervisor, Omada Controller |
| 20 | Trusted | Personal and approved admin devices |
| 30 | Servers | Jellyfin and other private services |
| 40 | Media | TVs, streaming devices, consoles |
| 50 | IoT | Smart-home devices |
| 60 | Guest | Internet-only visitors |
| 70 | SOC | Wazuh |
| 80 | Nextcloud app zone | Private Nextcloud VM |
| 81 | Public-project DMZ | KEV dashboard and portfolio VM |
| 90 | Attack Lab | Temporary controlled test systems |
| 99 | Parking | Unused switch ports; no routed subnet |

The one-NIC NucBox connects to an Omada switch trunk. A VLAN-aware virtual bridge gives each application VM its assigned VLAN, while **OPNsense** remains the router and default-deny firewall between zones. The public-projects VM must have no direct route or shared data mount into Nextcloud, Jellyfin, or Management. Traffic between containers in one VM or devices in one VLAN may not cross OPNsense, so guest and container controls still matter.

## Public and private access

```text
Public visitor → Cloudflare HTTPS → site-specific outbound tunnel
               → Public Projects VM, VLAN 81 → KEV or portfolio origin

Trusted client or dedicated Nextcloud VPN → OPNsense → Nextcloud HTTPS, VLAN 80
```

Each public-project connector needs only its own site origin and documented Cloudflare egress, including UDP/TCP 7844. The KEV and portfolio websites need no inbound WAN port forward or static public IP when published through their outbound tunnels. The dedicated Nextcloud VPN permits TCP 443 to the Nextcloud host. Jellyfin's TCP 8096 endpoint passed setup from the wired ParrotOS workstation. Playback for approved Trusted and Media clients remains to be tested after the NAS is attached. Remote playback is a separate decision.

Cloudflare's [public-route guidance](https://developers.cloudflare.com/tunnel/concepts/routing/) calls for a specific paid service to serve video and other large files. VPN access avoids designing Jellyfin streaming or private Nextcloud transfers around the ordinary public tunnel.

## Monitoring and recovery

Wazuh is planned to ingest OPNsense events, hypervisor and guest activity, NGINX and application logs, Docker events, and selected file-integrity changes. OPNsense sees the encrypted public tunnel connection, so public HTTP visibility depends on origin and application logs.

The deployed VMs share the NucBox's physical failure risk. The owner reported a tested Nextcloud restore and off-host backup copies. Automated network backups are deferred. CPU, RAM, disk, Wazuh retention, and Jellyfin transcoding still need measurement before allocating resources to the remaining services. A later ThinkCentre could host the Public Projects VM while retaining its VLAN 81 policy and public hostnames after a verified cutover.

## Stage 3 network cutover

**September 23, 2026 · VLAN segmentation and new SSIDs complete**

The project owner confirmed Stage 3 completion, successful completion of all stage tests, and creation of configuration backups on September 23. The September cleanup captures show authenticated management pages at `10.10.10.1` (OPNsense), `10.10.10.2` (switch), and `10.10.10.3` (AP) from Parrot OS.

During the earlier Step 9 validation, Parrot at `10.10.10.110` could not open the legacy switch and AP management pages. Correcting the firewall rule destination to `LEGACY_INFRA` and enabling the AP's Layer-3 Accessibility restored access. The owner confirmed approximately 10 minutes of troubleshooting with no household connectivity impact. Addresses in that incident describe the intermediate migration state, not an inventory of final management addresses.

The [management-access troubleshooting record](docs/06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md) preserves the earlier failure and recovery. The [Stage 3 completion record](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) records the owner-reported milestone, the new Parrot configuration evidence, and selected earlier process results. All screenshot assets in this review copy have been sanitized, including the nine historical incident images; actual wireless names are represented by functional roles. Later logs directly show blocked firewall-access attempts from Trusted, Media, and Guest. They do not individually demonstrate every inter-VLAN or guest peer-isolation test.

The September cleanup captures show removal of both temporary legacy permits and the temporary MGMT firewall-HTTPS permit. The `ADMIN_HOSTS` edit form shows only `10.10.20.110`, and Guest Network is enabled on both Guest bands. The owner later confirmed all three management pages opened, the unused Lab SSID was removed, and normal Wi-Fi still worked. A full post-cleanup segmentation retest is unrecorded. See the [completion record](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) for evidence and remaining follow-up.

Pre-VLAN internet performance was measured using [Measurement Lab](https://www.measurementlab.net/) on September 22, 2026:

| Connection | Download | Upload | Latency |
|---|---:|---:|---:|
| Wired | 898.45 Mbps | 39.51 Mbps | 14 ms |
| Wireless | 758.75 Mbps | 39.34 Mbps | 15 ms |

The wireless test used the 5 GHz band at approximately 5 feet from the AP.

The initial OPNsense configuration backup was successfully restored. Separate encrypted pre-VLAN backups were recorded on Parrot OS and an external 2 TB Seagate drive. New configuration backups were confirmed after Stage 3; their individual filenames, locations, and a separate restoration test were not supplied in this completion update. Earlier direct recovery access was tested through switch port 7 and Protectli physical port 3.

Versions recorded on September 22 were OPNsense `26.7.4-1`, switch firmware `3.0.29`, and AP firmware `1.2.4`. The supplied Omada captures use standalone management; Controller migration remains planned.

The September 23 completion set includes an internet speed result of **868 Mbps download and 35 Mbps upload**. Its client, VLAN, connection medium, and test conditions are not shown, so it is not a controlled comparison with the earlier wired or wireless baselines.

See the [September 22 progress report](docs/00_Project_Overview/03_Implementation_Progress_2026-09-22.md) for the pre-VLAN baseline and the [September 23 completion record](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) for Stage 3 evidence and follow-up.

## Status and validation roadmap

### Implemented and tested

- [x] Install Proxmox on the NucBox with VLAN 10 management and a VLAN-aware bridge
- [x] Deploy Public Projects VM 100 on VLAN 81 and validate external HTTPS for KEV and the portfolio
- [x] Deploy Nextcloud VM 101 on VLAN 80, validate direct Trusted HTTPS and off-LAN VPN access, and test desktop sync and phone access
- [x] Install Jellyfin in VM 102 on VLAN 30 and verify the initial private admin login

### Still to implement and verify

- [ ] Record the NucBox hardware and storage headroom for the remaining services, and verify VM startup after a host reboot
- [ ] Adopt switch/AP into the Omada Controller during a separate change and repeat trunk, SSID, DHCP, management, and isolation tests
- [ ] Mount the Jellyfin NAS share, add media libraries, and test approved-client playback and isolation
- [ ] Deploy Wazuh on VLAN 70 and validate log onboarding
- [ ] Confirm scheduled KEV refresh, broader cross-zone denials, and logging
- [ ] Run authorized Attack Lab tests and capture sanitized evidence
- [ ] Document the reported Nextcloud restore scope and verify broader off-host recovery

## Documentation

### Project overview

- [Project Summary](docs/00_Project_Overview/01_Project_Summary.md)
- [Build Phases](docs/00_Project_Overview/02_Build_Phases.md)
- [Implementation Progress — September 22, 2026](docs/00_Project_Overview/03_Implementation_Progress_2026-09-22.md)
- [Stage 3 Completion — September 23, 2026](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md)
- [NucBox and Service Deployment — December 9, 2026](docs/00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md)

### Network design

- [Planned Logical Topology](docs/01_Network_Design/01_Final_Logical_Topology.md)
- [VLAN and Subnet Plan](docs/01_Network_Design/02_VLAN_and_Subnet_Plan.md)
- [Firewall Rule Matrix](docs/01_Network_Design/03_Firewall_Rule_Matrix.md)

### OPNsense and Omada

- [OPNsense Interface and VLAN Plan](docs/02_OPNsense_and_Omada_Config/01_OPNsense_Interface_and_VLAN_Plan.md)
- [Omada Switch and Access Point Plan](docs/02_OPNsense_and_Omada_Config/02_TP_Link_Omada_Switch_and_AP_Plan.md)
- [Omada Controller Plan](docs/02_OPNsense_and_Omada_Config/03_Omada_Controller_Plan.md)

### NucBox VMs and services

- [NucBox Four-VM Host Plan](docs/03_Docker_and_Public_Services/01_NucBox_Docker_Host_Plan.md)
- [Public Projects and Cloudflare Tunnel](docs/03_Docker_and_Public_Services/02_NGINX_Reverse_Proxy_and_Public_Services.md)
- [Nextcloud Server Plan](docs/03_Docker_and_Public_Services/03_Nextcloud_Server_Plan.md)
- [Jellyfin Server Plan](docs/03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md)

### SOC, testing, and operations

- [Wazuh SOC Monitoring Plan](docs/04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md)
- [Attack Lab Plan](docs/05_Attack_Lab_and_Detections/01_Attack_Lab_Plan.md)
- [Hardening, Backup, and Operations](docs/06_Hardening_Backup_and_Operations/01_Hardening_Backup_and_Operations.md)
- [Management VLAN Access Troubleshooting — September 23, 2026](docs/06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md)
- [Planning Milestone](docs/07_Portfolio_Deliverables/01_Portfolio_Case_Study_Planning_Milestone.md)
- [Lessons Learned](docs/07_Portfolio_Deliverables/02_Lessons_Learned.md)
- [Sources and Documentation Links](docs/08_References/Sources_and_Documentation_Links.md)

## Responsible use

Testing is limited to systems and networks owned by the operator or explicitly authorized for testing. Intentionally vulnerable targets remain isolated. Planned controls are not treated as verified until implementation evidence is captured.
