# Portfolio Case Study — Implementation Milestone

**Project:** Segmented Home Network and SOC Monitoring Lab

**Evidence cutoff:** December 30, 2026 (initial implementation established December 17; later validation is explicitly scoped).

## Problem and approach

I replaced a flat home network with routed VLAN trust boundaries, protected administration, application-specific Proxmox guests and a dedicated SOC monitoring role. OPNsense, Omada, Docker Compose, Wazuh, Suricata and Cloudflare Tunnel provide a working environment to develop network defense, security operations, service hardening and disaster-recovery practices.

Public applications use individual outbound tunnels. Personal file storage is deliberately private, reached from approved local and VPN clients. The physical host remains a common failure domain, and traffic within a VLAN or host requires separate controls.

## Demonstrated outcomes

| Workstream | Achievement | Evidence boundary |
|---|---|---|
| Network design and cutover | Segmentation implemented, transitional management issue resolved, initial firewall recovery tested, selected routed permits/denials and VPN behavior verified | Not exhaustive; Media IPv4, Guest peer isolation, and independent WAN IPv6 remain open |
| Virtual infrastructure | Four persistent service roles provisioned; ordered startup configured for operational VMs and private file-data mount dependency verified | Actual host reboot and measured readiness untested |
| Public applications | Portfolio and KEV served through separate outbound tunnels; HTTPS redirects, TLS 1.2/1.3 and scheduled KEV refresh verified | Edge hardening, legacy-version rejection and final-hop certificate validation remain follow-up |
| Private applications | Nextcloud local/VPN HTTPS and client sync/file access passed; Jellyfin initial private setup passed | Media paused pending NAS; consistent application restoration still required |
| SOC and detections | Wazuh active; selected firewall, Linux authentication, web, refresh, connector and routed alert-only IDS telemetry; scoped synthetic positive/negative controls passed | Genuine feed correlation and broader event source/alert coverage unverified |
| Recovery | Five encrypted off-host backup artifacts passed checksum, decryption and archive-readability tests | No full restore or automated backup infrastructure; external user-data and index recovery need independent testing |

## Example: end-to-end monitoring

A controlled routed IoT HTTPS event traversed the gateway sensor and produced correlated Suricata and Wazuh alerts. Other selected tests proved web-access, authentication, connector registration and scheduled refresh ingestion. The exercise demonstrated event collection and correlation for those specific paths rather than blanket detection coverage or IPS enforcement.

## Resource and reliability considerations

The December 22 sampled normal-operation assessment showed low host CPU load, about 57% RAM utilization, and available storage headroom. The later indexer assessment showed 97 active primary shards, seven unassigned replicas and 16 green alert indices; the observed allocation remains single-node and no retention policy was configured. No peak workload or availability guarantee is established.

Recovery, controlled retention, remaining segmentation/transport validation, additional log onboarding and independently managed backup infrastructure take precedence over new services.

## Related evidence

- [Latest validation and roadmap](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md)
- [Stage 3 completion](../00_Project_Overview/04_Stage_3_Completion_2026-09-23.md)
- [Management-access incident](../06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md)
- [Wazuh monitoring](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md)
- [Resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md)
- [Interim backup evidence](../06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md)

This case study documents specific owner-recorded implementation and test results. It is not an independent security audit or certification; private configuration and original evidence are not published.
