# Stage 3 Completion: VLAN Segmentation and Wireless Cutover

**Historical evidence dates:** September 23–26, 2026. The owner reported Stage 3 completion, successful stage tests and configuration exports. This public summary preserves the evidence boundaries; detailed configuration views and source screenshots are retained privately rather than exposing the network's actual deployment map.

## Summary

The firewall, switch and access point were configured for role-based segmentation and restricted infrastructure management. The migration moved household wireless networks into separated trust roles. Temporary legacy management connectivity was used during the transition and was later removed. The [related troubleshooting record](../06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md) documents the cause and resolution at an appropriate level of abstraction.

## Cleanup changes

| Item | Historical observation | Evidence limit |
|---|---|---|
| Trusted administrative access | Scoped exceptions retained for an approved administration device; two misconfigured action indicators were corrected to block | Captured views establish displayed actions and selected denial events, not every effective packet path |
| Temporary management permits | Absent from the later cleanup rule view | Earlier and later screenshots compared; complete post-cleanup state/persistence not independently verified |
| Administrative host allowlist | Transitional entry absent in the later form | Displayed value only; not proof of the save operation |
| Guest wireless | Guest Network setting enabled on both bands | Configuration state is not a same-zone peer-isolation test |
| Temporary Lab wireless | Tag assignment became disabled in the status view | This did not prove the WLAN itself was disabled; owner later reported removal |
| Switch segregation | Role-specific memberships and ingress checks recorded | Capture did not establish all tagged/untagged egress or live cabling behavior |
| Configuration backups | Owner confirmed exports after initial Stage 3 | Separate restore test and refreshed cleanup backup scope not established |

A temporary lab network with missing tag assignment was treated as a conditional untagged-traffic risk. The source evidence did not prove that a client actually reached a management zone. The unused Lab wireless network was later removed, per the owner's report. Exact VLAN identifiers, switch port/PVID assignments, internal labels, firewall exception details and addresses are intentionally omitted.

## Validation and evidence

- The project owner reported the initial Stage 3 tests passed; individual runtime captures were not supplied for every test.
- Selected earlier Trusted, Media and Guest attempts to restricted firewall services appeared as blocked in OPNsense logs. A firewall-destination denial is not proof of host-to-host or wireless peer isolation.
- Reviewed management access was restored during the migration, but an entire post-cleanup routed-path matrix was not yet captured.
- Guest feature enablement was observed on both bands, with no associated Guest clients in the later snapshot. No controlled Guest peer-isolation result followed from it.
- The reported wired/wireless migration preserved normal household connectivity.

## Backups and performance

The initial pre-VLAN OPNsense restore had already passed, and encrypted configuration copies were recorded. Stage 3 exports were reported created; their separate restore scope and post-cleanup freshness were not independently established.

One subsequent internet-performance result measured **868 Mbps download and 35 Mbps upload**. The test medium, client and conditions are unknown, so the sample cannot be used as a controlled comparison with the earlier [September 22 baseline](03_Implementation_Progress_2026-09-22.md#performance-baseline).

## Evidence inventory and chronology

The original review distinguished earlier configuration views, later cleanup captures, runtime denial evidence and a throughput sample. The former public screenshot derivatives retained more deployment information than is needed for a portfolio. This revision replaces them with the scoped summaries above. It makes no new claim about source-file integrity, live network behavior, or changes to network settings. See the [publication guidelines](../../assets/screenshots/README.md).

## Later follow-up

On September 26, the owner reported that all three infrastructure management interfaces opened from the approved administration device, configuration exports were saved before the checks, the unused Lab wireless network was removed, and normal Wi-Fi continued working.

Subsequent service rollout and security validation are documented in the [December 9 deployment checkpoint](05_NucBox_and_Service_Deployment_2026-12-09.md), [December 17 checkpoint](06_Progress_and_Validation_2026-12-17.md) and [December 30 operational checkpoint](08_Progress_and_Validation_2026-12-30.md). The latest checkpoint records selected cross-zone and VPN validation while preserving Guest peer isolation, Media IPv4 and independent WAN-facing IPv6 testing as separate open work.
