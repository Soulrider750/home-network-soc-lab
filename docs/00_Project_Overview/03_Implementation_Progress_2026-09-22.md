# Implementation Progress: Core Network and Pre-VLAN Preparation

**Historical snapshot — September 22, 2026**, with dated later addenda. The [September 23 completion record](04_Stage_3_Completion_2026-09-23.md) documents the cutover; the [December 30 checkpoint](08_Progress_and_Validation_2026-12-30.md) is the latest consolidated operational status.

## Deployment status

Core OPNsense configuration and household migration onto the managed Omada wireless network were complete. VLAN separation, the new wireless networks, centralized controller adoption, virtualization services and the SOC were still planned at this date.

## Firewall preparation and recovery

An OPNsense configuration backup was exported, copied to separate encrypted storage and restored successfully. The direct local recovery paths for the firewall and switch were tested. New pre-VLAN exports were also captured for the firewall, switch and access point, with separate encrypted copies; their restoration was not independently tested. The ISP-provided WAN configuration was treated as dynamic. Actual addresses, physical recovery-port assignments, firmware versions, raw exports and backup locations are retained privately.

## Core network and wireless cutover

The existing network was temporarily maintained while the replacement segmented roles were prepared. Household clients associated successfully with the managed AP. Switch and AP were in standalone mode; controller adoption was planned separately. The migration goal was to move device groups into distinct trust zones and retire the previous wireless network only after normal connectivity was verified.

## Performance baseline

**Test service:** [Measurement Lab](https://www.measurementlab.net/) · September 22, 2026

| Connection | Download | Upload | Latency |
|---|---:|---:|---:|
| Wired | 898.45 Mbps | 39.51 Mbps | 14 ms |
| Wireless | 758.75 Mbps | 39.34 Mbps | 15 ms |

The wireless sample used 5 GHz near the AP. These are observed internet-performance samples, not inter-VLAN throughput or a controlled firewall isolation test. Client/adapter details were not recorded.

## Validation record

| Check | Result on September 22 |
|---|---|
| Initial OPNsense configuration recovery | Passed |
| Pre-VLAN encrypted configuration exports | Created for firewall, switch and AP |
| Direct recovery access | Tested |
| Household wireless migration | Multiple clients connected |
| VLAN addressing, DHCP and intended isolation | Not yet tested |
| Controller deployment | Not performed |

The next work was to verify logical network assignments, DHCP/DNS, policy and recovery, then migrate each group. See the [September 23 completion record](04_Stage_3_Completion_2026-09-23.md).

## December 16, 2026 implementation update

The owner had completed the segmentation cutover. Public Projects and Nextcloud were deployed under Proxmox; public tunnel routes, private HTTPS, dedicated VPN connectivity and sync were verified. Jellyfin passed initial private sign-in and remained paused pending NAS storage. The Wazuh manager was deployed, approved dashboard access worked, and selected alerts demonstrated end-to-end monitoring.

### Verified Wazuh telemetry

| Source | Observed result |
|---|---|
| OPNsense firewall | Scoped syslog delivery and authorized dashboard connection |
| Public-projects Linux guest | Controlled authentication event received |
| Portfolio and KEV NGINX | Controlled access and error events received |
| KEV refresh | Manual and scheduled success events received |
| KEV Cloudflare connector | Live registration event received |
| IoT Suricata pilot | Routed benign HTTPS test correlated between gateway and Wazuh |

These are selected events rather than general telemetry completeness. The [Wazuh monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) preserves summarized validation methods and follow-ups.

## December 17, 2026 IoT IDS baseline

The recorded observation window contained five test alerts and zero routine alerts, with the pilot signature enabled. The routed HTTPS test was matched in both OPNsense and Wazuh. The pilot was alert-only; no IPS or intra-zone visibility was demonstrated.

## December 18, 2026 Wazuh Suricata rule validation

The owner confirmed the existing decoder and pilot match; a synthetic feed-style sample parsed but did not match an alerting rule. This was a ruleset-coverage observation, not proof of a live ingestion outage. Later synthetic positive and five negative controls passed for the existing scoped expansion rule on December 23.

## IoT IDS ET Open/botcc observation review

The alert-only feed observation logged no genuine botcc detection; the seven-day Wazuh review found test alerts. The December 18 paired expansion event was initially associated with a later archive selection date and subsequently reconciled. First genuine feed correlation remains open.

## December 22, 2026 infrastructure resource baseline

Read-only host, SOC indexer and firewall measurements recorded low sampled CPU load, adequate available memory, low storage utilization and no sustained observed resource pressure. All four core Wazuh services were active; nine daily alert indices were green in a single-node yellow cluster, without an observed ISM policy. At this date only the public-projects VM had automatic startup enabled. See the [full baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md). The December 30 checkpoint supersedes startup configuration status and records archive integrity, while actual restart and recovery remain untested.
