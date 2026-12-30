# Firewall policy matrix

## Design principles

OPNsense is the routed inter-VLAN gateway. Default-deny policy restricts access between trust zones, with narrowly scoped exceptions for approved application traffic, management and telemetry. Guest and container security remains necessary for traffic that does not cross the routed firewall.

The matrices describe intended policy and selected observed behavior. They are not a current raw ruleset, enforcement-order export or exhaustive connectivity audit. Exact private endpoints, listener details, interface identifiers, alias names and administrative exceptions are maintained privately.

## WAN and external access

| Source and destination roles | Policy intent |
|---|---|
| Internet → application and infrastructure origin services | No direct application or administrative WAN forwards |
| Internet → dedicated private-service VPN | Permit only the configured authenticated VPN service |
| Public-project connectors → Cloudflare | Necessary outbound tunnel transport |
| Public-project workloads → feed/update and DNS services | Scoped outbound dependencies |
| Other workloads → external services | Narrow documented update and application requirements |

The public portfolio and KEV dashboard are exposed through separate outbound tunnels. Nextcloud is available via its authorized local or dedicated OpenVPN path, not a public ingress route. Remote Jellyfin playback is a separate future design decision. The private VPN provides a destination-specific route and limited application access rather than general network administration.

## Routed trust boundaries

| Source | Destination | Intended policy |
|---|---|---|
| Approved administrator | Management and SOC administration | Selected administrative access only |
| Approved Trusted client | Private file service | Required HTTPS access only |
| Dedicated private-service VPN client | Private file service | Required application access only |
| Approved Trusted or Media client | Private media service | Proposed restricted playback; runtime validation deferred pending NAS |
| Media clients | Unrelated server and Trusted workloads | Deny unnecessary reachability |
| Guest and IoT | Private and administrative zones | Deny by default |
| Public projects | Management, unrelated personal/private workloads and SOC administration | Deny by default |
| Private file service | Public projects, management and unrelated internal workloads | Deny by default |
| Approved workload and infrastructure log sources | SOC ingestion | Source- and service-specific telemetry; no implied dashboard access |
| Future Controller | Switch and AP management | Management-zone access only; scoped cross-zone exception if justified |
| Future Attack Lab | Production zones | Deny by default; only explicitly approved exercise paths |
| Parking/unused ports | Routed networks | No routed service |

Stateful return traffic supports legitimate initiated connections. A permitted telemetry path does not grant broad access to the SOC network. The current IoT IDS pilot sends alert logs from the firewall; the pilot does not require IoT clients to access Wazuh directly. New dependencies require scoped rules and positive/negative validation.

## Evidence and follow-up

| Control | Latest evidence | Remaining work |
|---|---|---|
| External IPv4 exposure | December 17 cellular scan found no TCP port classified open; matched firewall checks, verified VPN access and scan-block alerting | Repeat after changes; independently validate WAN IPv6 and correlate logs |
| Public web transport | December 28–30 HTTPS redirects, reachable published routes and TLS 1.2/1.3 negotiation | Legacy TLS rejection, HSTS, certificate-validated final-hop HTTPS and remaining container boundaries |
| Private Nextcloud | Local HTTPS and dedicated VPN connect/disconnect checks passed; sampled unrelated paths inaccessible | Corroborate remaining denials; full peer and route-policy testing |
| Administrative access | Approved workstation reached tested interfaces; non-administrative client did not | Review obsolete administrative exceptions |
| Cross-zone traffic | Selected public/private negative paths and scoped ingestion tested; some denials supported by firewall logs | Reconcile unmatched timeout results, Guest peer isolation and remaining Media runtime flows |
| SOC ingestion | Initial firewall, public-service, Linux and IoT IDS paths verified | Additional approved log sources, transport, retention and genuine feed-event correlation |
| Externally managed devices | Same-zone exposure considered | Assess separate restricted placement; no new rules or VLAN confirmed |

A connection timeout alone does not show which control blocked a connection. Confirm permitted traffic, denied traffic and matching firewall/log events; keep private evidence of exact rule fields, alias memberships and live host addresses. Do not broaden outbound access solely to eliminate expected default-deny activity.

See the [December 28–30 checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md), [December 17 WAN assessment](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md), and [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md).
