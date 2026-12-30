# Progress and Validation — December 23, 2026

**Historical checkpoint — December 23, 2026.** For later validation and recovery planning see the [December 30 checkpoint](08_Progress_and_Validation_2026-12-30.md).

This work consolidated previously deployed detection controls, implemented interim off-host backups, validated rollback of temporary administrative access, and checked operational health. It did not complete every recovery, segmentation, or monitoring acceptance test.

## Evidence and results

| Area | Outcome | Evidence boundary |
|---|---|---|
| Wazuh manager configuration | Existing scoped pilot and expansion rules, Suricata decoder, configured alerting threshold, scoped log listener and core service health inspected. | Existing scoped rule behavior verified; no new Wazuh rule deployment during this validation. |
| Suricata alert correlation | December 16–23 dashboard query showed four pilot alerts and one expansion alert. December 18 paired alerts appear in OPNsense and Wazuh. | The archive selection date is not the event timestamp. Seven OPNsense test alerts were retained in the reviewed older bucket; two earlier pilot alerts do not appear in this Wazuh query. No genuine ET alert identified. |
| Ruleset/API controls | Operator confirmed a synthetic ET COMPROMISED-style event matched the existing scoped expansion rule and that all five negative controls behaved as expected. | Synthetic ruleset validation does not establish a new live end-to-end feed match. |
| Suricata operations | Botcc and compromised feeds enabled with December 23 updates; pre-restart summary recorded 3,009,892 packets with zero capture drops and invalid checksums. | Sensor restarted and subsequent capture counters advanced. No broader IPS or sustained loss-free assertion. |
| Interim recovery | Encrypted off-host copies of core hypervisor configuration and all four VM system disks created; SHA-256 manifest passed. | Standalone extraction of embedded application archives, recovery and backup rotation remain open. |
| Temporary administrative access | Verified host SSH identity, limited the exception to the backup workstation and Proxmox host, streamed backups, ended the session, disabled the exception and confirmed the block both at the client and in firewall logs. | The operation did not enable SSH servers on guest VMs or change their existing hardening. |
| Post-backup service state | Public projects, private cloud and SOC guests running; media guest intentionally stopped. Nextcloud, Caddy, MariaDB and Redis up, MariaDB healthy; Nextcloud out of maintenance mode and no database upgrade required. Four Wazuh services active. | Screenshots confirm VM, container and service state; dashboard telemetry, Nextcloud file-access and public-service checks additionally reported passed by operator. Not an isolated restore test or end-to-end service SLO. |

See the [Suricata rule validation](../04_SOC_and_Monitoring/02_Suricata_Rule_Validation_2026-12-18.md) and [interim backup validation](../06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md) for evidence scope and recovery details.

## Current implementation state

- OPNsense, standalone Omada switch/AP, VLAN-aware Proxmox and the recorded services remain deployed. The earlier IPv4 WAN exposure and VPN validation are unchanged by this work.
- Public Projects and Nextcloud are operational; Jellyfin remains paused pending NAS media storage; Wazuh continues selected validated telemetry.
- IoT IDS remains alert-only; first genuine feed detection requiring correlation remains open.
- Core infrastructure configuration and VM disks now have an interim independent backup location. The guest application archives are embedded rather than standalone off-host exports; isolated restoration and routine backup scheduling are still pending.
- No new topology or trust-zone changes are claimed. The temporary administrative permit was reversed.

## Remaining validation order at this checkpoint

1. Revalidate the existing routed segmentation, Guest peer separation and policy logging using the documented matrix. Start with expected permits/denials and authorized, targeted tests; avoid changing policy simply to make test traffic succeed. Assess IPv6 paths independently where WAN IPv6 is provisioned.
2. Revisit Cloudflare origin-side transport and remaining service exposure checks; verify current endpoints and trust settings before any authorized change.
3. Continue SOC monitoring health, vulnerability-feed egress troubleshooting, first genuine ET match correlation, retention planning, telemetry coverage and outstanding connectivity hypotheses. Treat unconfirmed causes as hypotheses.
4. Independently extract and verify embedded archives; test matched application-data and VM recovery using isolated restoration. Establish backup retention and repeatable backup execution; plan NAS and offline copies separately.
5. Review VM startup dependencies, peak/resource and storage growth, paused Media Services and Controller adoption before further expansion. Document only verified outcomes and clearly label deferred work.

This was the suggested order at the time, not evidence of implementation. The later checkpoint records scoped segmentation, TLS, startup configuration and archive-readability results.

**Publication note:** This public record intentionally excludes raw private addressing, account names, passphrases, original checksums, configuration files, storage paths and unredacted screenshots. Private evidence and recovery instructions are retained separately by the operator.
