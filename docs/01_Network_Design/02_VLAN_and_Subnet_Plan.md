# VLAN and subnet design

OPNsense provides routing, gateway, DHCP/DNS and firewall functions for the routed networks. Separate network roles limit unnecessary reachability between household clients, management, monitoring and public/private workloads. Actual VLAN identifiers, subnets, gateway addresses, DHCP ranges, device reservations and physical port assignments are maintained in the private inventory rather than this public repository.

| Network role | Addressing approach | Purpose |
|---|---|---|
| Management | Restricted/reserved | Firewall, switch, AP, hypervisor; future Controller |
| Trusted | DHCP with approved administration exceptions | Personal and authorized client devices |
| Private servers | Static/reserved for deployed services | Jellyfin and approved private services |
| Media clients | DHCP | TVs and approved media clients |
| IoT | DHCP | Smart devices with constrained access |
| Guest | DHCP | Internet-oriented visitor access |
| SOC | Reserved/static | Wazuh monitoring and restricted administration |
| Private file service | Reserved/static | Nextcloud, separate from public projects |
| Public-project DMZ | Reserved/static | Portfolio and KEV origins and tunnel connectors |
| Attack Lab | Reserved for controlled future tests | Temporary authorized lab systems |
| Parking/unused | No routed subnet or DHCP | Disabled/unused switch ports |

This table is design-level, not a live export of leases, reservations or switch membership. Actual allocation and reserved-address conflicts must be checked privately before provisioning devices.

## Migration and validation chronology

- **September 23:** The Stage 3 cutover established separate wired and wireless roles. Management interfaces migrated from the legacy network; selected device membership and wireless mapping were recorded. The AP guest-network setting was observed, but same-VLAN Guest peer isolation was not demonstrated. An unused Lab SSID was later removed, preserving the planned Attack Lab zone. The historical switch membership captures did not, by themselves, establish every tagged or untagged behavior or a routed interface for internal switch-only VLANs. See the [Stage 3 completion record](../00_Project_Overview/04_Stage_3_Completion_2026-09-23.md).
- **October–December:** The hypervisor uplink was configured for management and workload VLANs, and the public, private file, private media and SOC guests were provisioned with role-separated interfaces. During private media setup, the server network had no active DHCP range and the guest used static addressing. Documented deployment and telemetry demonstrate selected paths rather than a complete trunk or interface audit. The Controller remains planned.
- **December 28–30:** Tested internal wireless clients and active guests had link-local IPv6 addresses; reviewed LAN interfaces did not show global IPv6 addressing, a routed IPv6 default gateway or enabled router advertisements. External IPv6 test access worked, but independent firewall WAN-target and log correlation is still outstanding. Selected inter-zone and VPN access outcomes were validated; Media IPv4 policy was reviewed without runtime allowed/denied application tests. No dedicated externally managed-device network was created in this checkpoint.

Keep the public-projects guest separate from private data and management networks; retain an unrouted parking role for unused ports. Recheck DHCP, tagging, addressing, peer isolation and firewall behavior before adding or moving workloads.

See the [latest validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md), [OPNsense interface plan](../02_OPNsense_and_Omada_Config/01_OPNsense_Interface_and_VLAN_Plan.md), and [switch/AP plan](../02_OPNsense_and_Omada_Config/02_TP_Link_Omada_Switch_and_AP_Plan.md).
