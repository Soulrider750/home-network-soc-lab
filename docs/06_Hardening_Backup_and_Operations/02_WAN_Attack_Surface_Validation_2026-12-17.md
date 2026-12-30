# WAN attack-surface validation — December 17, 2026

**Historical external IPv4 baseline.** The project owner used Nmap from an independent cellular connection to test their own network. Scope included the full TCP port range, a common UDP port sample and the dedicated private-service VPN. IPv6 was outside this test.

## Intended WAN exposure

The OPNsense WAN policy and NAT review identified a narrow inbound allowance for the dedicated authenticated OpenVPN service. The portfolio and CISA KEV dashboard use outbound Cloudflare Tunnels; application and infrastructure origins do not require direct inbound WAN forwards.

## Evidence and interpretation

| Check | Observation | Interpretation |
|---|---|---|
| Full IPv4 TCP scan | Nmap classified all 65,535 ports as filtered; 45,665 were reported network-unreachable and 19,870 without response | No TCP port was classified open from this location; the network-unreachable probe group does not establish packet delivery |
| Targeted TCP retest | Standard web services and a TCP check of the VPN listener returned filtered without response | Corroborated the tested TCP results |
| Common UDP sample | All 50 ports returned open or filtered without response | Silence did not distinguish a listening service from filtered traffic |
| Intended VPN service | UDP probe returned open or filtered; authorized OpenVPN access and Nextcloud HTTPS succeeded through the cellular connection | Independent service access confirmed the intended VPN path |
| Firewall and SOC | Matching initial inbound scan blocks were logged, and Wazuh correlated repeated blocks | Establishes enforcement and alerting for matched events, not every individual probe |

Configuration review plus successful authorized VPN access and corroborated scan blocks support the intended WAN policy within the tested scope. UDP sampling was limited. The actual external address, test-source address, listener details, raw logs and precise policy exceptions are not published.

## Follow-up

The [December 28–30 checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) confirmed working independent IPv6 connectivity and reported timeouts in subsequent IPv6 probes, but did not conclusively identify a globally reachable firewall WAN target or provide matching firewall logs. Independent WAN IPv6 validation remains open; do not claim that this historical IPv4 baseline establishes universal IPv6 filtering.

Repeat external exposure checks after material configuration changes, use an independently sourced connection, and correlate probe scope with private firewall and Wazuh evidence. Validate the authorized VPN application path and public edge HTTPS separately from direct-origin exposure. Keep raw evidence private.

See the [firewall policy matrix](../01_Network_Design/03_Firewall_Rule_Matrix.md), [operations record](01_Hardening_Backup_and_Operations.md) and [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md).
