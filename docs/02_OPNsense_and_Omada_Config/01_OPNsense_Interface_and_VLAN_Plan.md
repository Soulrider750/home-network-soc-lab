# OPNsense Interface and VLAN Plan

## Hardware and responsibilities

The Protectli Vault V1410 runs OPNsense for WAN connectivity, VLAN gateways, DHCP/DNS, inter-VLAN firewall policy, and VPN access. Forwarding logs to Wazuh is planned. OPNsense handles inter-VLAN routing for the NucBox and switch.

| Protectli port | Planned role |
|---|---|
| Port 1 | ISP/WAN |
| Port 2 | Trunk to Omada switch; VLANs 10–90 including new VLAN 81 |
| Port 3 | Optional emergency maintenance path |
| Port 4 | Future use |

## Routed VLANs

| Interface | VLAN | Purpose |
|---|---:|---|
| MGMT | 10 | Infrastructure, hypervisor, and Omada Controller administration |
| TRUSTED | 20 | Personal and approved admin devices |
| SERVERS | 30 | Jellyfin and private services |
| MEDIA | 40 | Media clients |
| IOT | 50 | Smart-home devices |
| GUEST | 60 | Visitors |
| SOC | 70 | Wazuh |
| NEXTCLOUD | 80 | Private Nextcloud application zone |
| PUBLIC_PROJECTS | 81 | KEV dashboard and portfolio tunnel origin |
| ATTACKLAB | 90 | Controlled test systems |

Create each interface and gateway on the OPNsense LAN trunk. Validate DHCP/reservations, DNS, outbound updates, and default-deny behavior from each zone. VLAN 99 remains an unrouted switch parking VLAN.

## WAN and remote access

The KEV dashboard and portfolio each use their own outbound Cloudflare Tunnel from VLAN 81. These tunnels provide the public web path. Nextcloud and Jellyfin use private application endpoints. Keep application and infrastructure management ports off WAN.

The dedicated OpenVPN instance on OPNsense pushes a route to the Nextcloud host only (`/32`). Its client rule permits TCP 443 to that host. Approved Trusted clients use HTTPS directly. See the [deployment record](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) for test results.

Jellyfin is installed on media-services VM 102 in VLAN 30. The owner verified setup and administrator login on TCP 8096 from the wired administration client. The VM is stopped pending the NAS media library. Any later remote playback needs a separate access design that preserves the Nextcloud VPN scope. See the [Jellyfin plan](../03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md).

## DNS and logging

Use public DNS only for the two approved public-site hostnames mapped to their respective tunnels. Use internal or VPN DNS for private application names. Forward OPNsense firewall and VPN events to the Wazuh ingestion endpoint through a specific rule once it is deployed. Keep Controller, switch, and AP management traffic within VLAN 10 where possible, with cross-VLAN adoption exceptions limited to documented endpoints and ports.

Export the OPNsense configuration after baseline setup and major policy changes, then test recovery.
