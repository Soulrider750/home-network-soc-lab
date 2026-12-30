# OPNsense interface and VLAN plan

## Responsibilities

OPNsense provides WAN connectivity, routed VLAN gateways, DHCP/DNS, stateful firewall policy and a dedicated private-service VPN. The firewall is the intended layer-3 boundary for managed switching and the Proxmox guests. The public documentation uses functional interface roles instead of the live interface names, VLAN identifiers, gateway addresses or physical port layout.

| Interface role | Purpose |
|---|---|
| WAN | Upstream internet connectivity |
| LAN trunk | Tagged/untagged network segments through managed switching |
| Management | Restricted infrastructure and hypervisor administration |
| Trusted, Media, IoT, Guest | Distinct policy for approved clients, smart devices and visitors |
| Private services | Separate file-service and media/server roles |
| Public projects | Isolated public application origin and connector zone |
| SOC | Wazuh ingestion and restricted administration |
| Attack Lab | Reserved for controlled exercises |

The parking role is unrouted and reserved for unused switch ports. Validate actual interface membership, IP allocation, DHCP, DNS, and default-deny policy against the private configuration after any change. Historical cutover records establish specific functional paths rather than a complete live export.

## WAN and VPN

The portfolio and CISA KEV application use separate outbound Cloudflare Tunnels. They do not require direct inbound application forwards. Dedicated OpenVPN access provides authenticated remote HTTPS access to Nextcloud only; approved Trusted clients have a direct local HTTPS path. The tunnel routes only the intended destination, rather than providing general management access.

During earlier VPN setup, the VPN connected but HTTPS initially timed out. Scoped TCP MSS normalization restored the tested application path; the precise packet-loss cause was not independently established. Connected/disconnected access checks later passed. The December review demonstrated the expected VPN route and sampled negative paths but does not replace comprehensive route-policy or peer-isolation testing.

Jellyfin setup and private administrator login were verified earlier. The guest was intentionally stopped pending media storage. Any later remote playback must use a separately evaluated design and preserve the private file-service VPN scope.

## Operations checkpoints

- **December 7–9:** The owner investigated application slowdown on an externally managed client. Personal wireless and wired performance observations and firewall-bound denials did not establish the cause. Do not adjust rules without correlating an affected flow; restricted placement of externally managed endpoints remains under review.
- **December 17:** The external IPv4 baseline observed no TCP ports classified open at the test location. Some probes were reported unreachable; matching inbound blocks and Wazuh alerts established enforcement for those correlated events. The firewall and NAT review and successful cellular VPN test supported the intended remote-access policy.
- **December 22:** A read-only resource baseline showed normal-workload headroom on the firewall. This was not a maximum-throughput, VPN or IPS performance test. The reported CPU temperature was implausible, and thermal-reporting accuracy, firewall state limits, swap and Suricata drop counters require verification.
- **December 28–30:** Selected routed access boundaries passed with matching firewall events for some flows; uncorroborated negative tests remain connectivity observations only. Internal inspected LAN interfaces were not globally IPv6-addressed, but independent external WAN IPv6 validation remains open. Media IPv4 policy inspection did not validate runtime application paths.

## DNS, telemetry and recovery

Public DNS is reserved for approved public tunnel routes. Private application names use appropriate internal or VPN DNS. The current IoT Suricata pilot is alert-only IDS; EVE events and firewall events reach Wazuh through scoped log-forwarding paths. Earlier pilot and synthetic rule controls verified the tested ingestion and alert behavior, not IPS blocking, same-VLAN visibility or correlation of a genuine feed-generated IDS event.

Keep Management, SOC and application access independent; onboard only required log sources and verify transport, retention and end-to-end ingestion per source. Avoid a general administration or egress exception.

The pre-VLAN firewall configuration restore was tested, and later configuration exports were recorded. Confirm the scope of the latest off-host firewall export and revalidate recovery for subsequent changes. Automated network backups remain deferred.

For evidence and limitations, see the [firewall policy matrix](../01_Network_Design/03_Firewall_Rule_Matrix.md), [December 22 resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md), [December 17 WAN assessment](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md), [December 28–30 checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md), and [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md).
