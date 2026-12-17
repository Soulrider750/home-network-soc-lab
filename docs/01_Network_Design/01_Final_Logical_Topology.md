# Logical Topology — December 17, 2026

This diagram shows the recorded deployment and intended boundaries as of the December 17 checkpoint; it is not a live inventory or proof of every route. The NucBox runs Proxmox with management on VLAN 10, the public-projects VM on VLAN 81, the Nextcloud VM on VLAN 80, and the media-services VM on VLAN 30. The December 9 deployment checkpoint covered three VM roles; Jellyfin was stopped pending NAS storage. The later [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) confirms VM 103 is running Wazuh on VLAN 70, bringing the persistent application VM count to four created roles. The Omada Controller remains planned. See the [deployment record](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) and [December 17 validation checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) for evidence and outstanding validation.

![Home network and SOC lab logical topology as of December 17, 2026](../../assets/diagrams/logical_topology_2026-12-17.png)

The [editable SVG](../../assets/diagrams/logical_topology_2026-12-17.svg) and PNG distinguish verified paths from pending work. The [previous target diagram](../../assets/diagrams/logical_topology_final.svg) is retained as a historical planning artifact; its optional general VPN paths are not part of the implemented dedicated Nextcloud VPN.

## Zones and physical path

OPNsense on the Protectli is the gateway and default-deny firewall for routed VLANs. Its LAN trunk reaches the Omada switch. The switch connects the AP. The target NucBox trunk carries VLANs 10, 30, 70, 80, and 81 over a single Ethernet port. The October cutover confirmed untagged Management VLAN 10 on that port and tagged VLAN 81 on the NucBox and firewall uplinks. The later Wazuh deployment also establishes the tested VLAN 70 telemetry path. Deployed guests are placed on their respective VLANs through a VLAN-aware bridge; full trunk membership and all future workload paths must be verified before deployment. The hypervisor must not route between VLANs.

| Zone | Systems and status | Intended access boundary |
|---|---|---|
| VLAN 10 Management | OPNsense, Omada switch/AP and NucBox hypervisor deployed; separate Omada Controller container planned | Approved administrator access. Any future management VPN requires separate approval and validation. |
| VLAN 81 Public-project DMZ | Public-projects VM deployed with KEV and portfolio in separate Docker Compose projects; each has NGINX and its own `cloudflared` connector | Public sites through separate outbound tunnels |
| VLAN 80 Nextcloud app | Nextcloud, database and cache deployed in one VM | Approved Trusted and dedicated Nextcloud VPN clients only |
| VLAN 30 Servers | Jellyfin installed in media-services VM 102; VM stopped pending NAS library at the December 9 checkpoint. | Private setup and administrator login verified from the wired administration client. Approved Trusted and Media playback remains planned. |
| VLAN 70 SOC | Wazuh manager, indexer and dashboard running in VM 103 | Restricted dashboard; verified VM 100 agent ingestion and OPNsense firewall / IDS syslog |
| VLANs 20/40/50/60/90/99 | Trusted/Media clients, IoT, Guest, temporary Attack Lab, unused-port parking | Each has its own documented policy |

The Omada Controller belongs in a separate NucBox management container on VLAN 10. Its resource allocation still needs validation in the [controller plan](../02_OPNsense_and_Omada_Config/03_Omada_Controller_Plan.md); the container does not count as one of the four application VMs.

## Numbered routes

| Label | Intended path | Evidence / status |
|---|---|---|
| R1 Public web | Visitor → Cloudflare HTTPS → site's outbound tunnel → VLAN 81 NGINX → KEV or portfolio | Both public sites returned HTTPS 200 on December 9. The later cellular test found direct IPv4 TCP 80 and 443 filtered. Comprehensive origin isolation remains open. |
| R2 Private files | Approved Trusted client or dedicated OpenVPN client → OPNsense → VLAN 80 Nextcloud TCP 443 | Trusted HTTPS and off-network VPN access passed; broader cross-zone and WAN denial tests remain open. |
| R3 Private media | Approved Trusted or Media client → OPNsense → VLAN 30 Jellyfin on TCP 8096 | Private administrator login tested; VM stopped pending NAS. Playback and denial tests remain open; remote media access is a separate design decision. |
| R4 Administration | Approved admin client → VLAN 10 infrastructure or restricted VLAN 70 dashboard | Infrastructure and Wazuh dashboard management access documented; Controller planned. No administrative VPN access is established by this checkpoint. |
| R5 Telemetry | OPNsense and monitored VMs → specific Wazuh ingestion endpoints on VLAN 70 | VM 100 public-project NGINX/tunnel/refresh events and guest sudo authentication, plus OPNsense filterlog and VLAN 50 alert-only Suricata EVE syslog, verified in Wazuh. Broader source onboarding remains open. |
| X Blocked | Direct WAN access to application/management ports; Public-project VM → personal or management zones; Guest/IoT/Attack Lab → internal zones by default | Selected Stage 3 denials and the [external IPv4 WAN baseline](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) are recorded. Comprehensive post-deployment segmentation testing remains open. |

Each public site's tunnel is established **outbound** across OPNsense and the Omada trunk. Cloudflare uses the corresponding tunnel to reach each site. The dedicated OpenVPN endpoint on OPNsense provides remote HTTPS access to Nextcloud only.

Traffic between devices in the same VLAN or containers inside one VM can bypass OPNsense's inter-VLAN policy. Guest firewalls, container boundaries, and application authentication remain necessary. The OPNsense Suricata pilot observes routed IoT VLAN 50 traffic in alert-only mode; it is not an IPS or a sensor for same-VLAN IoT traffic. Consider a separate restricted zone for externally managed endpoints rather than treating them as trusted personal or administrative clients; no network change is confirmed. All four VMs and any NucBox-hosted controller still share one physical failure domain, so off-host backups and restore tests are part of the plan.
