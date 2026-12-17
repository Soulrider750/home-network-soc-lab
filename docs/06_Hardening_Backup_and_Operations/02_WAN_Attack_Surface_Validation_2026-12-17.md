# WAN Attack-Surface Validation — December 17, 2026

**Status:** External IPv4 baseline recorded. The operator ran Nmap from a ParrotOS workstation tethered to a cellular hotspot, off the home network. The assessment covered TCP ports 1–65535, 50 common UDP ports, and the configured OpenVPN UDP listener. IPv6 was outside this test.

## Expected WAN exposure

The OPNsense WAN rules and NAT port forwards showed one inbound allowance, the dedicated OpenVPN UDP listener for private Nextcloud access. The portfolio and KEV dashboard are published through outbound Cloudflare Tunnels. Direct web, private application, and management ports are expected to be filtered from the Internet.

## Results

| Check | Observation | Interpretation |
|---|---|---|
| Full IPv4 TCP scan | Nmap classified all 65,535 ports as `filtered` and reported 45,665 `net-unreach` and 19,870 `no-response`. | No TCP port was classified as open from this test location. Probe delivery for the `net-unreach` group remains unverified. |
| Targeted TCP retest | TCP 80, TCP 443, and a TCP probe to the configured VPN port all returned `filtered (no-response)`. | The short retest corroborated filtering for these three TCP ports. |
| Common UDP ports | All 50 ports returned `open\|filtered (no-response)`. | With no replies, Nmap could not distinguish listening services from filtered traffic. |
| Targeted OpenVPN UDP check | The configured VPN port returned `open\|filtered (no-response)`. | A successful OpenVPN connection over cellular and subsequent access to Nextcloud independently confirmed the intended UDP listener and private application path. |
| Firewall and SOC evidence | OPNsense logged inbound blocks during the initial scan. Wazuh correlated repeated blocks from the same source and generated an alert. | The events confirm firewall enforcement and alerting for the matched initial probes. |

The configuration review and the cellular connection test support the expected WAN policy for the tested paths. UDP coverage was limited to the common-port sample and the dedicated VPN check. The public write-up uses aggregate counts and omits the WAN address, scan source address, VPN configuration details, and raw logs.

## Repeat validation

- Recheck the WAN rules, port forwards, and VPN settings before testing after a configuration change. Include applicable IPv6 policy and addresses in a separate baseline.
- Use an independent off-network connection. Record the time, test scope, port states, matching firewall events, and any Wazuh correlation.
- Validate the private path through the authorized VPN client. Verify public HTTPS separately using the normal portfolio and KEV hostnames.
- Keep raw evidence private and publish a sanitized summary.

See the [firewall rule matrix](../01_Network_Design/03_Firewall_Rule_Matrix.md), [operations record](01_Hardening_Backup_and_Operations.md), [Wazuh monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md), and [project checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md).
