# Lessons Learned

This running journal distinguishes design tradeoffs, tested outcomes, and outstanding validation. See the [December 30 checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) for current status.

## Design decisions and tradeoffs

| Decision | Reason | Validation still needed |
|---|---|---|
| Four VMs on one host | Separate public projects, personal data, internal media, and SOC workloads | Confirm host capacity, virtual bridge isolation, and restart/restore behavior |
| Dedicated public-projects zone | Put KEV and portfolio workloads in a different routed zone from Nextcloud | Systematically test blocked cross-zone paths |
| Dedicated Nextcloud VPN and private Jellyfin access | Keep private files and video off the public-project tunnels | Verify broader Nextcloud denial paths; verify approved Jellyfin playback after NAS setup and assess remote access separately |
| Cloudflare Tunnel for public sites | Publish KEV and portfolio without inbound website port forwards | Public HTTPS and selected origin/tunnel telemetry were verified. A cellular IPv4 test found direct WAN web ports filtered. Broader failure logging remains open. |
| Omada Controller in management zone | Centralize switch/AP management without exposing the controller | Verify container compatibility, capacity, adoption, and recovery |
| Wazuh in SOC zone | Correlate firewall, network IDS, guest and service events | Initial alerts verified; expand guest and hypervisor coverage, file integrity, retention and recovery |

A hypervisor outage affects every hosted VM, including Wazuh. Off-host archives have been verified in individual cases, and the owner reported a tested Nextcloud restore; those results do not establish whole-host or SOC recovery. Another host can be added later when capacity or maintenance needs justify it.

## Implementation journal

| Date | Problem or observation | Cause or limitation | Change or lesson | Evidence |
|---|---|---|---|---|
| Sep 22 | Firewall recovery procedure required validation | Backups alone do not prove recoverability | Successfully restored the initial OPNsense configuration; recorded direct recovery access and encrypted copies | [Pre-VLAN progress](../00_Project_Overview/03_Implementation_Progress_2026-09-22.md#firewall-preparation-and-recovery) |
| Sep 23 | Routed management access failed during VLAN migration | Incorrect destination alias and AP Layer-3 access setting | Corrected scoped rule and enabled required device access; removed temporary rules after migration | [Incident record](../06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md) |
| Sep 23–26 | Configuration evidence and runtime tests did not cover the same scope | Screenshots of configuration and selected blocked traffic cannot establish every isolation path or persistence | Retain source captures privately; publicly summarize retest and wireless-removal results | [Stage 3 evidence](../00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) |
| Dec 9 checkpoint | Nextcloud VPN connected but HTTPS timed out | Underlying packet-loss cause unconfirmed | Scoped TCP MSS normalization restored the tested client paths; retain the VPN-only access boundary | [Nextcloud deployment](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md#private-nextcloud-deployment) |
| Dec 7 | Managed-client web application slowdown despite healthy reported internet speed samples on other devices | Root cause not established; firewall blocks alone are not causal evidence | Compare affected endpoint/application behavior and path-specific logs before changing network policy | Owner-reported troubleshooting; [current checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) |
| Dec 9 checkpoint | Jellyfin installation needed controlled repository access | Initial DNS and HTTPS requests hit default deny; installed APT URI also needed correction | Validate narrow rules and repository configuration instead of broadening all server-zone access; defer playback evidence until storage is attached | [Jellyfin setup](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md#private-jellyfin-setup) |
| Dec 11 | Production KEV release upgrade | Deployment status and data integrity require separate evidence from source-release availability | Verified encrypted pre-upgrade backup checksums, retained previous images and deployment lock, performed controlled refresh and public/origin checks | [KEV publication status](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md) |
| Dec 16 | A tunnel encrypts traffic at the gateway; inspecting firewall traffic alone cannot establish web activity | Gateway telemetry lacks individual public HTTP request detail | Forward NGINX, KEV refresh and connector journal entries through the public-projects Wazuh agent; keep the logging override across web/tunnel recreations | [Wazuh monitoring](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) |
| Dec 16 | IDS visibility depends on traffic traversing the sensor | Same-VLAN switching may bypass the gateway; a pilot alert is not proof of general detection capability | Verified routed IoT IDS test from OPNsense through Wazuh, restored the test rule, and deferred broader deployment until alert volume is reviewed | [IoT IDS pilot](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#iot-ids-pilot) |

## Ongoing lessons to validate

- A successful scheduled KEV refresh on December 16 proves the tested scheduled event, not indefinite reliability.
- Validating VPN reachability and a disconnect test is not equivalent to a comprehensive WAN or cross-zone exposure assessment.
- Endpoint trust can differ even within the same VLAN. Work-device separation was discussed, but no configuration change is established.
- The December 17 off-network IPv4 assessment established a scoped baseline, not comprehensive exposure proof. The December 30 IPv6 review remains incomplete.
- December 30: TLS success at the edge is not evidence of authenticated final-hop encryption. A configured startup order is not boot recovery; GPG and compressed-stream integrity are not application restoration. Independent tests are still required.
- Publish technical methodology and evidence boundaries, not real operational address maps, source screenshots or production detection fingerprints.
