# Wazuh SOC Monitoring Plan and Implementation Status

**December 30, 2026:** Wazuh is deployed; selected log sources, custom detection pilots, vulnerability-feed refresh, indexer health review, startup configuration and interim backup checks are recorded. These results do not establish complete telemetry, isolation, rule coverage or recovery. See the [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) for the cross-service backlog and [December 22 resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) for the earlier comparison point. Host identifiers, live log sources, exact configuration paths, detection fingerprints and raw logs are kept private.

## Purpose and placement

Wazuh manager, indexer, dashboard and supporting services run in the dedicated SOC guest. Recorded Threat Hunting searches confirm use of the dashboard. Restrict administration to approved management paths and scope ingestion independently. Selected allow/deny outcomes were tested; the complete policy and log-correlation matrix remains open. An earlier correction of manager-local naming was verified in new alerts.

Wazuh shares a physical host with some monitored workloads. Host-level logs, off-host backups and measured recovery are important because a host outage can affect both the workload and its visibility.

## Log sources and coverage

| Source | Recorded status | Remaining evidence |
|---|---|---|
| OPNsense | Firewall syslog and approved dashboard-connection pilot verified. IoT Suricata pilot and expansion tests reached Wazuh. | Broader firewall allow/deny, VPN, policy-change and IDS telemetry; first genuine ET feed-event correlation |
| Omada Controller | Planned; adoption and log export not verified | Adoption, administrator actions, controller health |
| Proxmox hypervisor | Planned onboarding; not verified | Host authentication, updates, VM lifecycle and configuration changes |
| Public projects | Test Linux authentication, NGINX access/error, KEV refresh success and KEV tunnel registration delivered; selected rules verified | Broader Linux authentication, Docker lifecycle, portfolio tunnel health, failure and anomaly detection |
| Nextcloud | Application deployed; ingestion not verified | Authentication, application errors, database/backup status, Linux auth and container activity |
| Media services | Initialized and stopped pending NAS; ingestion not verified | Authentication/playback errors, Linux auth and container activity |
| SOC | Manager-local events, active core services, resource and storage headroom recorded | Service-health alerting, retention, administrative actions and independent recovery |
| Temporary Attack Lab | Planned; operating infrastructure pilots documented separately | Formal isolated scenarios and repeatable reports |

The encrypted public WAN tunnel does not expose HTTP request plaintext to the gateway. Correlate origin, application, tunnel and guest telemetry for public-site visibility.

## Verified firewall and Linux authentication pilot

The [December 16 implementation update](../00_Project_Overview/03_Implementation_Progress_2026-09-22.md#december-16-2026-implementation-update) records firewall syslog reaching Wazuh, with a custom pilot alert for an approved dashboard HTTPS connection. The public-projects agent separately reported a controlled sudo event. These are positive delivery tests, not complete firewall or authentication monitoring.

The [December 17 external WAN baseline](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) added a denial example. OPNsense logged blocks during the authorized scan, and Wazuh generated an alert after correlating repeated blocks from the same source.

## Verified public NGINX logging

Both NGINX containers send access and error output through Docker's journald driver; the public-projects agent forwards journal entries to Wazuh.

| Source | Result |
|---|---|
| Portfolio | Standard HTTP error/not-found event and service-specific custom error pilot verified |
| KEV web | Standard HTTP access-denial event and service-specific custom error pilot verified |

The custom pilots distinguish the designated origin and controlled test markers. The exact production matching values are retained privately. Compare authorized test requests with application and SIEM timestamps, decoded fields and matching rules; do not infer generic anomaly coverage from the pilot matches.

## Keep the KEV journald override on future deployments

The KEV deployment uses a Compose logging override for its web and tunnel services. Retain the override in controlled private configuration and include it alongside the active Compose manifest when the corresponding services are recreated. Before an approved deployment, inspect the merged Compose configuration for the correct driver and tag; afterward verify the driver, container health, journal forwarding and public metadata availability. Use deployment-specific file names, manifests and environment files from private inventory rather than hard-coding them in public documentation.

The deployment verified the web container was healthy using the intended journald logging configuration, with successful public metadata access.

## KEV tunnel monitoring

The KEV tunnel connector sends registration events through the system journal, forwarded by the public-projects agent and matched by a custom decoder and rule. A live connector registration triggered the intended alert. The public metadata check also succeeded after this test. For future validation, correlate the corresponding event identity and timestamp across journal and SIEM.

## KEV refresh monitoring

The scheduled KEV refresh service emits structured status events to the journal. The public-projects agent forwards these entries, and a custom decoder and rule recognize successful refreshes.

- **Manual refresh verified:** A live controlled refresh produced its expected success alert in Threat Hunting.
- **Scheduled refresh verified:** A timer-triggered success alert appeared on December 16.

Compare the actual scheduled journal event and published release evidence with the matching Wazuh alert. Refresh-failure coverage remains open.

## IoT IDS pilot

Suricata runs in alert-only IDS mode on the monitored IoT zone. OPNsense forwards selected EVE JSON alerts to Wazuh; a custom decoder parses the JSON envelope and a narrow pilot rule matches the intentionally benign test signature. [VLAN plan](../01_Network_Design/02_VLAN_and_Subnet_Plan.md) · [OPNsense IDS guidance](https://docs.opnsense.org/manual/ips.html#general-setup)

**Live alert verified.** The benign pilot alert appeared in OPNsense and Wazuh Threat Hunting, including a fresh test after a manager restart. To repeat an authorized test, correlate the privately recorded signature, test timestamp, severity and decoded source/destination fields.

**Routed HTTPS verified.** An IoT client made an approved HTTPS request to the public KEV application, received HTTP 200, and the owner matched the expected pilot alert across OPNsense and Wazuh. The original pilot configuration was restored after the test.

**24-hour alert baseline verified.** Over the December 16–17 observation period, OPNsense recorded five test alerts and zero routine alerts in the sample, when only the pilot signature was enabled. Initial Threat Hunting searches returned no results; a narrowed follow-up around the recorded timestamp confirmed the routed-test match.

**December 18 isolated decoder and rule validation.** The historical pilot matched and expected EVE fields parsed. A synthetic sample derived from the pilot and using a different signature parsed in the Ruleset test utility but matched no alerting rule at that time. It demonstrated a gap for the tested sample, not a missed genuine feed alert. The proposed broader rule was not deployed during that checkpoint. See [the rule validation record](02_Suricata_Rule_Validation_2026-12-18.md).

Same-segment local traffic may bypass the gateway sensor; these tests do not prove IPS blocking or full local visibility.

### ET Open/botcc observation review

On December 22 the owner confirmed alert-only mode, a loaded ET Open/botcc feed and successful Suricata rule reloads. A temporary expansion-test signature was disabled at the review. OPNsense showed test alerts and zero genuine botcc detections in the reviewed logs; seven-day Wazuh searches also showed test alerts only. The expansion test appeared in both OPNsense and Threat Hunting, matched an existing scoped custom rule and was later confirmed to have occurred on December 18 (December 19 was the archived log selection date). A contemporaneous manager-local alert-file check found no Suricata matches.

The December 23 feed screen confirmed ET Open/botcc and ET Open/compromised enabled and recently updated. Genuine feed-event correlation remains pending; compare actual signature ID and timestamp across firewall and SIEM when a match is available. Preserve both existing custom rules rather than installing the superseded candidate.

### December 23 rule and observation validation

The manager custom rule files and decoder were inspected. Existing pilot and additional scoped non-pilot behavior were confirmed, and the operator reported that an isolated synthetic ET COMPROMISED-style positive matched the scoped rule while five negative controls behaved as expected. Exact rule IDs, matching expressions, source selectors and threshold values are not included in this public record. These synthetic tests supplement—not replace—live delivery evidence.

A broader December 16–23 Wazuh search returned five Suricata events, four pilot matches and one expansion match. The December 18 paired alerts correlate with OPNsense. The reviewed archived firewall bucket contained seven test alerts and the more recent one showed none. No genuine feed match was identified; absence of observed alerts is not proof of the absence of threats or complete telemetry. Earlier Suricata packet/drop measurements were reported as a sample, not a continuous loss guarantee. See the [rule validation record](02_Suricata_Rule_Validation_2026-12-18.md).

## December 22 resource and retention baseline

The [read-only infrastructure assessment](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) recorded approximately 4.5 GiB available guest RAM, 28% root filesystem usage, low CPU activity and no active swapping during the short sample. The manager, indexer, dashboard and Filebeat were active. This verifies observed service states and headroom, not health-alert coverage or full ingestion.

The single-node indexer was yellow with all 74 primary shards active, seven replica shards unassigned, no pending tasks, JVM heap at 56% and filesystem usage at 31%. All nine daily alert indices observed from December 14–22 were green and open, holding about 6,000 indexed documents and 17 MB of alert data. The current date was incomplete; the earliest date could also have been partial. These are general alert counts, not IDS-specific counts or a future sizing guarantee.

The index-management query returned no configured policies or managed alert indices. Automatic ISM retention/deletion had not been configured for these observed indices; other cleanup mechanisms were not assessed. No resource, index, detection or retention changes were made during that baseline.

## December 28–30 operational follow-up

Wazuh vulnerability intelligence logs showed successful refresh/rescan cycles. A separate firmware-metadata refresh failure and outbound HTTPS denials warrant exact process/destination correlation; do not infer that the blocked traffic broke Wazuh feed updates or expand SOC egress without evidence.

The single-node cluster remained yellow with 97 active primaries and seven unassigned replicas. A sampled assignment was explained by same-shard allocation restrictions. All 16 alert indices were green, with about 14,600 documents and approximately 31 MB of alert data; observed filesystem use was about 32%. No ISM policies or managed alert indices were returned. Increased December 24 volume reflected operator-reported demonstration and website scanning traffic in part, not a conclusion about every alert.

Proposed searchable retention is approximately 90 days, with significant case evidence retained longer; this is a target, not an enabled rule. Establish independent index snapshot/export and restore before deleting any data. The SOC guest now participates in staged automatic startup, and core service units were enabled. Actual host restart and fresh telemetry recovery have not been verified. The encrypted VM system archive passed checksums, decryption and compressed-stream integrity—not restoration. See the [December 28–30 checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md).

## File integrity monitoring

Choose guest-specific targets for service configuration, deployment manifests and sensitive operating-system files. Avoid recursive monitoring of large data stores without measuring overhead and alert noise. Keep precise monitored paths and production configuration private; maintain separately verifiable backups and restoration procedures.

## Validation and remaining coverage

### Recorded pilot results

- [x] Verify corrected manager-local identity in new alerts.
- [x] Verify scoped OPNsense firewall syslog and Linux authentication.
- [x] Verify NGINX access and service-specific error pilots.
- [x] Verify KEV manual/scheduled refresh-success and tunnel-registration telemetry.
- [x] Verify alert-only IoT IDS pilot delivery and historical expansion match.
- [x] Validate isolated decoder parsing, historical pilot and a non-pilot sample without an alert match during the December 18 checkpoint.
- [x] Confirm existing scoped non-pilot rule and positive/negative synthetic controls (December 23).
- [x] Record normal-operation CPU/RAM, disk, indexer and alert volume/retention baseline (December 22).
- [x] Archive SOC configuration, create encrypted off-host VM backup and confirm post-backup service states (December 23).
- [x] Verify vulnerability-feed refreshes, review indexer and ISM status, configure guest startup and validate encrypted archive readability (December 28–30).

The telemetry tests establish specific paths and conditions, not comprehensive threat detection. The IDS is alert-only and does not imply prevention or visibility outside the monitored zone.

### Pending validation

- [ ] Observe and correlate a genuine ET feed detection in OPNsense and Wazuh; expand coverage only after fresh measurement and approved change testing.
- [ ] Failed SSH/application logins, alert quality and benign baselines.
- [ ] Reconcile selected negative-path outcomes without matching firewall events.
- [ ] Approved additional VM/host log onboarding and firewall log categories.
- [ ] File-integrity, container lifecycle, service-health, missing-telemetry, failed-refresh and tunnel interruption detections.
- [ ] Independently extract the embedded configuration archive; test isolated manager/agent, rule/decoder and index restoration.
- [ ] Verify index recovery before approved retention/deletion; track replica allocation without modifying settings solely for green cluster health.
- [ ] Verify actual boot/service readiness and new alert ingestion after planned host restart; investigate ancillary update egress without broadening required access.
- [ ] Capture longer host/guest resource and alert-growth histories before expansion.

The [Attack Lab plan](../05_Attack_Lab_and_Detections/01_Attack_Lab_Plan.md) defines isolated exercises; the [operations record](../06_Hardening_Backup_and_Operations/01_Hardening_Backup_and_Operations.md) tracks hardening and recovery.
