# Wazuh Suricata Rule Validation

**Home Network and SOC Lab** | December 18, 2026; follow-ups December 22–23, 2026

**Status:** Historical decoder and pilot behavior validated on December 18; broader candidate discussed but not deployed at that checkpoint. December 23 inspection and operator-reported isolated tests established the existing scoped non-pilot rule's behavior, with historical live expansion-test corroboration. Genuine feed-event correlation and broader sensor coverage remain open.

**Environment:** Wazuh in the dedicated SOC guest and OPNsense Suricata in alert-only mode on the monitored IoT zone. Exact production detection configuration, custom rule identifiers, threshold and source selectors are retained in private operational documentation.

## Objective and test scope

Determine whether the existing Wazuh decoder parses non-pilot Suricata EVE alerts and whether a matching Wazuh rule generates an alert. The December 18 observation used the Wazuh Ruleset test utility, not live traffic or the complete production syslog pipeline.

## Findings

The operator reported successful configuration inspection, historical pilot matching, field extraction and synthetic event decoding.

| Test | Reported result |
|---|---|
| Existing decoder and rule | Passed; existing custom pilot rule matched its intended benign signature |
| Historical pilot event | Passed; decoder and expected rule matched |
| EVE field extraction | Passed; event type, signature, signature ID, severity, network endpoints/ports and protocol parsed |
| Synthetic ET BOTCC-style sample | Decoded successfully; no alerting rule matched in the December 18 test |

The synthetic sample was derived from the historical pilot with altered signature text. It was not a genuine Emerging Threats detection.

**December 18 assessment:** The non-pilot sample parsed successfully but produced no matching Wazuh alert. This identifies the tested gap, not evidence that all ET Open events will be missed. Wazuh alert absence alone cannot establish absence of firewall IDS detections. Raw historical test output was not supplied; results are operator-reported. No production rule changes were performed or reported at this validation.

## Historical proposed detection rule — December 18 candidate

The December 18 candidate proposed consuming parsed Suricata alert events and excluding the existing benign pilot. It was not installed or tested at that checkpoint. The later review identified that the proposed custom rule identifier was already occupied, and that the existing non-pilot rule used additional scope conditions. The candidate is therefore superseded for the tested use case; it is not a deployment instruction.

This historical design discussion preserves the detection reasoning, not production matching expressions. On any expansion, choose an unused custom identifier, test the exact proposed conditions in isolation and evaluate alert volume before production use.

## December 22 follow-up: observation and resource baseline

The [ET Open/botcc observation review](01_Wazuh_SOC_Monitoring_Plan.md#et-openbotcc-observation-review) records alert-only mode, a loaded feed and successful rule reloads. The temporary expansion signature was disabled when reviewed. OPNsense showed test alerts and zero genuine botcc events in the reviewed logs; Wazuh Threat Hunting results showed test alerts only.

A historical expansion-test alert appeared in both OPNsense and Wazuh and matched an existing scoped custom non-pilot rule. December 23 screenshots clarified the event date as December 18 rather than the December 19 archived selection date. The owner confirmed the rule already existed in the manager configuration; the current manager-local alert-file check returned no Suricata matches. This evidence supports a selected expansion match, not deployment of the broader proposed candidate or correlation of a genuine feed alert.

The [December 22 resource utilization baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) separately recorded active Wazuh core services, no apparent sustained normal-workload bottleneck, yellow single-node cluster health with all 74 primary shards active, nine green alert indices with about 17 MB of data, and no configured ISM policy. These read-only findings establish sampled capacity, not IDS detection quality, remediation or retention changes.

## Historical deployment gate — December 19 plan, December 22 status

This is a historical proposed workflow, superseded for the tested scope by the December 23 inspection and control tests below. It remains a reference for future approved expansion, not an outstanding request to install the previous candidate.

1. Review active IDS configuration and correlate available positive and negative evidence.
2. Preserve private timestamps, signatures, counts, configuration backups and matching SIEM evidence.
3. Inspect existing rules and use a distinct unused identifier for any new rule; never overwrite the verified pilot to force a match.
4. Validate the configuration with the vendor-supported ruleset tooling and test matching in an isolated session; include historical pilot, non-pilot alert and non-alert/malformed samples.
5. If a change is necessary and approved, activate it during a change window. Retest health, ordinary ingestion and controlled end-to-end delivery and separately verify dashboard indexing and alert volume.
6. Record exact production configuration/recovery information privately. Publish only sanitized evidence and qualified results.

**Rollback:** If validation or service health fails, restore the pre-change configuration, validate it, perform required service activation in the approved maintenance window, and verify the previous pilot and ordinary telemetry.

## December 23 follow-up: existing scoped rule confirmed

The custom decoder and rule definitions were inspected without adding a separate rule. The manager and expected syslog listener were active. There were distinct matching rules for the original pilot and the monitored non-pilot alert scope. The previous candidate was not the current definition and was not needed to reproduce the tested conditions.

| Evidence | December 23 result |
|---|---|
| Historical live alerts | December 16–23 search returned five Wazuh events: four pilot matches and one expansion match. The December 18 paired events were present in OPNsense and Wazuh. |
| OPNsense archived and recent views | Seven historical test alerts in the reviewed archive; recent bucket contained no alerts. Two older firewall pilot events were not shown in the widened Wazuh search; cause not established. |
| Synthetic controls | Operator reported successful isolated ET COMPROMISED-style positive matching and five expected negative outcomes. These were not genuine threat events or fresh end-to-end tests. |
| Feed status | ET Open/botcc and ET Open/compromised enabled and recently updated; no genuine feed event identified in the review. |
| Sensor health | Sampled pre-restart packet measurement showed no drops; counters reset and resumed afterward. This is not a continuous zero-loss guarantee. |
| SOC health | Manager, indexer, dashboard and Filebeat active in initial and post-backup checks. |

**Disposition:** The scoped rule validation is complete. Preserve functioning pilot and non-pilot behavior. Genuine ET feed-event correlation by timestamp/signature remains pending and rule/sensor expansion requires new scope and verification. Alert-only operation does not demonstrate inline blocking or visibility of same-segment traffic. Quiet logs alone do not establish absence of threats.

## References

- [Wazuh SOC and monitoring plan](01_Wazuh_SOC_Monitoring_Plan.md)
- [Wazuh: Testing decoders and rules](https://documentation.wazuh.com/4.14/user-manual/ruleset/testing.html)
- [Wazuh: Custom rules](https://documentation.wazuh.com/4.14/user-manual/ruleset/rules/custom.html)
- [Wazuh: Ruleset XML syntax](https://documentation.wazuh.com/4.14/user-manual/ruleset/ruleset-xml-syntax/rules.html)
- [Wazuh: Configuration validation](https://documentation.wazuh.com/4.14/user-manual/reference/daemons/wazuh-analysisd.html)
- [Wazuh: Alert logging settings](https://documentation.wazuh.com/4.14/user-manual/reference/ossec-conf/alerts.html)

**Publication scope:** Dates and observed results are retained; raw logs, actual network endpoints, private filenames, current matching conditions and exact detection fingerprints are excluded from this public record. No broader production rule deployment, genuine ET detection or automatic remediation is asserted.
