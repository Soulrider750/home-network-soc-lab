# Omada switch and wireless access point plan

## Design

Managed switching and a VLAN-capable access point maintain separation of infrastructure, household clients and virtual workloads. PoE supplies the access point. OPNsense remains the routed policy boundary; the switch and AP apply layer-2 membership and wireless client separation. The actual hardware inventory, port numbers, PVIDs, tagged/untagged membership and household wireless names are kept privately.

| Functional connectivity | Intended role |
|---|---|
| Firewall uplink | Trunk carrying routed zone assignments |
| Access point uplink | Management and separate wireless network roles |
| Hypervisor uplink | Management and approved guest workload networks |
| Wired client ports | Access roles for the intended client devices |
| Future lab ports | Isolated controlled-testing role |
| Unused ports | Disabled or assigned to unrouted parking |

Verify membership and tagging on both ends before changes. Disable or park genuinely unused ports. Do not infer tagging merely from a membership view; verify PVID and per-port settings separately in the private configuration.

## Wireless policy

| Functional wireless role | Intended purpose |
|---|---|
| Trusted | Authorized personal clients |
| Media | Media and streaming clients |
| IoT | Smart devices |
| Guest | Visitors |
| Attack Lab | Reserved for future approved exercise clients |

Keep wireless administration restricted. Add multicast/discovery reflection only for a specific approved and tested use case, rather than enabling broad cross-zone discovery.

## Recorded migration and operational checks

- **September 23:** Stage 3 configuration evidence recorded the management and client membership and PVID state. Several ports were parked at that checkpoint. The cleanup capture did not prove tagged/untagged handling for all memberships.
- **September wireless follow-up:** The Guest Network feature was enabled on both bands; same-zone Guest peer isolation was not directly tested. The unused Lab SSID was subsequently removed, and the owner confirmed normal Wi-Fi remained available. The planned Attack Lab network was retained.
- **October–December:** The hypervisor port was moved out of the parked setup and configured to carry management and selected workload roles. Public-project and Wazuh deployments confirmed intended paths, not full trunk membership. Private Jellyfin administrator login succeeded earlier; runtime playback remains deferred.
- **December 7:** Personal wired and wireless speed observations during a managed-client slowdown were separate point-in-time tests, not evidence of a switch, AP or firewall root cause.
- **December 28–30:** IoT and Guest clients had internet access and could not reach sampled internal destinations. Matching IoT denial logs were recorded; Guest enforcement attribution and peer-isolation testing remain open. Media network assignment and policy were reviewed without runtime application testing. External IPv6 validation remains outstanding.

## Controller integration

The Omada Controller is planned in an isolated management container on the hypervisor. Restrict administration to approved clients, keep the controller and managed devices within management policy, and do not extend the existing private-service VPN to controller access.

Back up standalone switch/AP settings before adoption. Adopt one device at a time, then verify firewall and hypervisor uplinks, wireless role mapping, client DHCP/DNS, management reachability, permitted applications and denied paths. Export an independent Controller backup and rehearse recovery and device reconnection. Container compatibility and resource requirements remain to be validated.

See the [Stage 3 record](../00_Project_Overview/04_Stage_3_Completion_2026-09-23.md), [December 28–30 checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md), [Controller plan](03_Omada_Controller_Plan.md), and [network design](../01_Network_Design/02_VLAN_and_Subnet_Plan.md).
