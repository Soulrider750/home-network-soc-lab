# VLAN and Subnet Plan

The plan uses `10.10.x.0/24` addressing. OPNsense supplies each routed VLAN's gateway. VLAN 81 is the separate public-project zone used by the KEV dashboard and portfolio. This table describes the design and known configuration choices; it is not a live DHCP or port-membership audit.

| VLAN | Name | Subnet | Gateway | DHCP | Purpose |
|---|---|---|---|---|---|
| 10 | Management | 10.10.10.0/24 | 10.10.10.1 | Limited/reserved | OPNsense, switch, AP, hypervisor, Omada Controller |
| 20 | Trusted | 10.10.20.0/24 | 10.10.20.1 | Yes | Personal and approved admin devices |
| 30 | Servers | 10.10.30.0/24 | 10.10.30.1 | Static; no active DHCP at VM 102 setup | Media/internal-services VM, Jellyfin, private services |
| 40 | Media | 10.10.40.0/24 | 10.10.40.1 | Yes | TVs, streaming devices, consoles, media clients |
| 50 | IoT | 10.10.50.0/24 | 10.10.50.1 | Yes | Smart-home devices |
| 60 | Guest | 10.10.60.0/24 | 10.10.60.1 | Yes | Internet-only visitor access |
| 70 | SOC | 10.10.70.0/24 | 10.10.70.1 | Reserved/static | SOC VM and Wazuh ingestion/dashboard |
| 80 | Nextcloud app zone | 10.10.80.0/24 | 10.10.80.1 | Reserved/static | Private Nextcloud VM, separate from public projects |
| 81 | Public-project DMZ | 10.10.81.0/24 | 10.10.81.1 | Reserved/static | Public-projects VM, KEV, portfolio, NGINX, and per-site tunnel connectors |
| 90 | Attack Lab | 10.10.90.0/24 | 10.10.90.1 | Planned: yes or reserved | Reserved for future temporary test systems; unused Lab SSID removed |
| 99 | Parking/Unused | No routed subnet | None | No | Disabled or unused switch ports |

## September 23, 2026 observed state

Cleanup captures C05–C07 (`234511`, `234523`, and `234534`) still showed 13 switch VLAN records and the previously recorded PVIDs: 999 on Port 1, 10 on Port 2, 99 on Port 3, 40 on Port 4, 99 on Ports 5, 6, and 8–10, and 20 on Port 7. The membership views still showed Port 3 absent from VLAN 99 and Port 7 as a member of VLANs 10 and 20. These views do not prove tagged or untagged handling.

VLAN 999 remained visible only as a switch VLAN labeled `OPNsense` with Port 1 as its member. The evidence does not establish a routed VLAN 999 interface, subnet, gateway, or DHCP service, so none is added to the routed VLAN plan. Browser management remained visible at `10.10.10.1` for OPNsense, `10.10.10.2` for the switch, and `10.10.10.3` for the AP. These captures establish the addresses used for those sessions, not how the addresses were assigned or reserved. Cleanup capture C03 showed the `ADMIN_HOSTS` alias containing only `10.10.20.110`; it does not establish an exhaustive management-access policy review.

Cleanup status capture C08 (`234633`) showed the Trusted, Media, IoT, and Guest wireless roles still mapped to VLANs 20, 40, 50, and 60. It showed the AP's `Guest Network` feature enabled on both bands. Guest peer-to-peer isolation remains unverified in that capture. The owner reported removing the unused Lab SSID on September 26. VLAN 90 remains reserved for future lab use. See the [Stage 3 completion report](../00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) for the historical captures and follow-up.

## October–December deployment changes

At the NucBox cutover, switch port 3 changed from its September PVID 99 to untagged Management VLAN 10/PVID 10. Public-project VLAN 81 was tagged on the firewall and NucBox uplinks. VMs 100, 101 and 102 were created on VLANs 81, 80 and 30 respectively. VLAN 30 had no active DHCP range when VM 102 was installed using a static address. Later [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) confirms Wazuh running in VM 103 on VLAN 70, with tested ingestion from VM 100 and OPNsense. The management controller on VLAN 10 remains planned.

The December 9 deployment record does not constitute a current DHCP or VLAN membership export. Validate the remaining target zones and repeat isolation checks after changes. No dedicated work-device VLAN or changed subnet assignment is confirmed. See the [December 17 validation checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) for open checks.

## Address inventory and proposed reservations

| Device/service | Address | Status |
|---|---|---|
| OPNsense Management gateway | 10.10.10.1 | Observed management address |
| Omada switch management | 10.10.10.2 | Observed management address |
| Omada AP management | 10.10.10.3 | Observed management address |
| NucBox hypervisor management | VLAN 10, tracked in private inventory | Deployed |
| Omada Controller | TBD on VLAN 10 | Planned |
| Media/internal-services VM 102 | 10.10.30.20/24 (static) | Jellyfin installed and initial login verified; VM stopped pending the NAS media library at the latest recorded checkpoint. |
| SOC VM 103 | VLAN 70; verify address against private inventory | Wazuh running; the proposed 10.10.70.10 reservation is not confirmation of the actual address. |
| Nextcloud VM 101 | 10.10.80.20 | Deployed |
| Public-projects VM 100 | 10.10.81.10 | Deployed |

The September captures record the OPNsense, switch, and AP management addresses. See the [deployment record](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) for the NucBox and VM checkpoints. Check the live inventory for conflicts before choosing the Omada Controller's management address or creating another VM. Keep the public VM on VLAN 81 only, avoid VLAN 1 for production clients, and keep VLAN 99 unrouted.
