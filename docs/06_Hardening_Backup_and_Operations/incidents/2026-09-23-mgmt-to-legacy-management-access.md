# Troubleshooting record: Management access during VLAN migration

**Historical incident · September 23, 2026**

| Field | Record |
|---|---|
| Implementation stage | Stage 3, Management VLAN validation |
| Category | Network configuration and device management |
| Troubleshooting duration | Approximately 10 minutes, confirmed by the project owner |
| Household connectivity impact | None, confirmed by the project owner |
| Outcome | Management access restored; temporary access later removed |
| Evidence | Owner report and contemporaneous firewall and AP configuration captures; raw evidence remains private |

## Summary

During the management network migration, an approved administration client could not open the switch and access point management pages on the existing legacy network. The other connectivity checks, including the firewall administration page, worked according to the owner.

The routing firewall initially logged blocked HTTPS activity toward the AP. Later observations included outbound HTTPS pass entries and separate inbound HTTP blocks, but a pass entry did not prove a completed web session. The owner corrected the intended management exception's destination: it had referenced the new Management network instead of the legacy device addresses. The AP's Layer-3 Accessibility setting was also enabled.

After both corrections, access to the switch and AP succeeded from the approved client and the legacy network, as reported by the owner. The error was limited to administration; household connectivity remained available. This incident is not a comprehensive segmentation or recovery test.

## Evidence and analysis

| Stage | Observation | Evidence boundary |
|---|---|---|
| Initial test | The administration client could not open the legacy management interfaces | The owner confirmed the failure and that the other checks passed |
| Firewall observation | HTTPS traffic toward the AP was blocked initially | Firewall logs established the recorded packet decisions |
| Intermediate retest | Outbound HTTPS pass entries coexisted with separate inbound HTTP blocks | Different protocol/destination flows must not be treated as one connection; a pass does not establish login |
| Corrected exception | Destination changed to a host-specific alias representing the intended legacy endpoints | The owner reported the original misconfiguration; the later rule form showed the corrected destination |
| Rule-order observation | A redundant temporary permit was placed below the internal-network block; the earlier permit had a broader transport scope than required for the intended HTTPS test | The historical configuration supported a least-privilege and rule-order cleanup recommendation; it did not establish other services listening |
| AP configuration | Layer-3 Accessibility enabled, ordinary HTTP server disabled, HTTPS administration available | Configuration was directly visible; the separate effects of each corrective change were not independently isolated |
| Recovery | Owner reported successful switch and AP management access from both source networks | The captures supported the configuration changes, not independent proof of every successful login |

The approximate troubleshooting duration derives from the owner, not a calculated elapsed time from screenshots. The precise correction sequence and timezone were not independently documented. Device IPs, private alias names, rule positions, precise listener details, screenshots, filenames and the actual firewall export are excluded from this public record.

## Root cause and correction

The temporary firewall exception did not match the destination hosts on the legacy network. Correct interface selection and a valid source definition do not compensate for an incorrect destination. The corrected alias represented the intended device endpoints rather than the new management subnet. The owner also enabled the AP's vendor-supported cross-subnet management option, Layer-3 Accessibility, with HTTP disabled.

The two changes were both present when recovery was reported. The AP option applies specifically to the AP and does not independently explain the switch's behavior.

The rule ordering also mattered: an earlier matching quick block would prevent a later permit from being evaluated. A redundant temporary rule and the necessity of broader transport scope therefore warranted cleanup rather than maintaining unnecessary permissions.

- [OPNsense firewall documentation](https://docs.opnsense.org/manual/firewall.html)
- [Omada standalone AP management guidance](https://support.omadanetworks.com/us/document/13128/)

## Recovery and later cleanup

The owner confirmed four successful source/target checks: switch and AP access from the management administration client, and both interfaces from the legacy network. The owner also confirmed no impact to household connectivity. Persistence across a reboot and access from unauthorized networks were not tested as part of this incident.

Later Stage 3 evidence showed the switch and AP operating on the Management network. Cleanup captures showed both temporary legacy exceptions and a temporary firewall-HTTPS permit removed, and the authorized-administration source definition narrowed. The owner confirmed current management access. The interim incident policy is not the present-state policy.

See the [Stage 3 completion record](../../00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) and the [December 28–30 validation checkpoint](../../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) for subsequent scoped network tests and remaining validation.

## Lessons

- Evaluate source, destination, protocol and the actual required service independently when a routed management test fails.
- Firewall logs describe the recorded packet decision, not whether an application completed a session.
- Compare HTTP and HTTPS flows separately and avoid adding access simply to remove expected denials.
- Validate device-level management restrictions in addition to routed firewall policy.
- Remove obsolete temporary access and check actual policy order, least privilege, authorized access and negative controls.
- Preserve private original evidence and configuration backups; publish aggregate findings and explicit evidence limits rather than addresses, rule exports or administrative screenshots.

This historical troubleshooting record preserves the observed failure, correction, outcome and lessons without reproducing operational identifiers. It is not a substitute for current policy or an exhaustive configuration audit.
