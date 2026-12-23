# Wazuh SOC Monitoring Plan and Implementation Status

**Status as of December 23, 2026: deployed; selected onboarding and detection pilots verified; observed-workload resource baseline and interim off-host backup recorded.** Wazuh is no longer a planned-only workload. The record below preserves implemented configuration and recorded live tests; it is not an assertion that every planned telemetry source, isolation control, or recovery path has been validated. See the [December 17 progress checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) and [December 22 infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md).

## Purpose and placement

Wazuh 4.14.11 runs in the NucBox SOC VM (VM 103) on VLAN 70. The manager, indexer, dashboard, and supporting components run in that VM. Recorded Threat Hunting results confirm dashboard use. Restrict dashboard and administration access to approved management paths; the complete allow/deny test matrix is still outstanding. Document narrow ingestion exceptions separately from dashboard access.

After correcting VM 103's hostname from `soz-wazuh` to `soc-wazuh`, new manager-local alerts showed `agent.name` as `soc-wazuh`.

Wazuh shares physical hardware with the services it monitors, so a NucBox outage affects both workloads and monitoring. Host-level logs and off-host backup evidence remain important.

## Log sources and coverage

| Source | Recorded status | Remaining evidence |
|---|---|---|
| OPNsense | TCP filterlog and approved dashboard HTTPS event verified (`100100`). IoT VLAN 50 Suricata pilot and expansion tests reached Wazuh (`100105` and `100106`). | Broader firewall allow/deny coverage, VPN connections, policy changes, broader IDS coverage, first genuine ET Open/botcc alert in Wazuh |
| Omada Controller | Planned; controller adoption and log export not documented as complete | Adoption, administrator actions, controller health |
| NucBox hypervisor | Planned onboarding; not verified | Host authentication, updates, VM lifecycle, configuration changes |
| Public-projects VM | Test sudo event (5402); NGINX access/error events, KEV refresh success, KEV tunnel registration delivered through the Wazuh agent; selected rules verified | Broader Linux auth, Docker lifecycle, portfolio tunnel health, comprehensive failure and anomaly detection |
| Nextcloud VM | Application deployed; Wazuh ingestion not verified | Authentication, app errors, database/backup status, Linux auth, Docker events |
| Media/internal-services VM | Jellyfin setup completed, VM still stopped pending NAS at the December 22 resource baseline; Wazuh ingestion not verified | Authentication/playback errors, Linux auth, Docker events |
| SOC VM | Manager-local alert identity verified after hostname correction; the December 22 read-only resource baseline recorded the four core services active, guest storage headroom, and unmanaged alert indices | Service-health alerting, retention policy, administrator actions, and backup/recovery validation |
| Temporary Attack Lab | Planned; selected controlled detection pilots already documented on operating infrastructure | Full scenario set on isolated targets and repeatable reporting |

Because the public tunnel is encrypted across the WAN, OPNsense cannot inspect individual HTTP requests inside it. Correlate NGINX, application, tunnel, and guest telemetry for public-site visibility.

## Verified firewall and Linux authentication pilot

The [December 16 implementation update](../00_Project_Overview/03_Implementation_Progress_2026-09-22.md#december-16-2026-implementation-update) records OPNsense filterlog reaching VM 103 over TCP syslog, with rule `100100` recording an approved Wazuh dashboard HTTPS connection. The VM 100 agent also reported a test sudo command under rule `5402`. These are scoped delivery tests; they do not establish complete firewall or authentication monitoring.

The [December 17 cellular WAN baseline](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) added an inbound denial example. OPNsense logged blocks during the initial scan, and Wazuh generated an alert after correlating repeated blocks from the same source.

## Verified public NGINX logging

Both NGINX containers write access logs to stdout and error logs to stderr. Docker sends both streams to journald on VM 100, and the `public-projects` Wazuh agent forwards the journal events to VM 103.

| Service | Journal tag | Access alert verified in Threat Hunting | Error alert verified in Threat Hunting |
|---|---|---|---|
| Portfolio | `nginx-portfolio` | Rule `31101` for an HTTP `404` | Pilot `100101`, level `3`, for the missing-file `[error]` with `wazuh-portfolio-error-live.txt` |
| KEV web | `nginx-kev` | Rule `31101` for the HTTP `403` with `wazuh-kev-error-live` | Pilot `100102`, level `3`, for the `/data/` directory-index `[error]` with `wazuh-kev-error-verify` |

The error pilots use parent rule `31100` and match the service's program name, NGINX error text, and test marker. The pilot files are `nginx_portfolio_pilot.xml` and `nginx_kev_pilot.xml` under `/var/ossec/etc/rules/` on VM 103. In Threat Hunting, filter on agent `public-projects` and the relevant rule ID, then confirm the marker in `full_log`.

## Keep the KEV journald override on future deployments

Keep `/etc/kev-dashboard/compose.logging.yaml` on VM 100 across releases. It sets the logging driver to `journald` for `web` with tag `nginx-kev` and for `tunnel` with tag `cloudflared-kev`. Pass the override as the second `-f` file whenever you recreate either service, using the active release at `/opt/kev-dashboard/current` and the production environment file.

Before recreating the service, use the same `-f` and `--env-file` arguments with `config web` or `config tunnel`. Inspect the logging block and confirm `journald` and the expected tag. With the intended image already on VM 100, run the command below for `web`. To recreate only the connector, use `tunnel` as the final service argument.

```bash
sudo docker compose \
  -f /opt/kev-dashboard/current/compose.yaml \
  -f /etc/kev-dashboard/compose.logging.yaml \
  --env-file /etc/kev-dashboard/compose.env \
  up -d --no-deps --no-build --pull never --wait --wait-timeout 90 web
```

The KEV rollout verified the web container was healthy with the `journald` driver and `nginx-kev` tag. The public `/data/metadata.json` endpoint returned HTTP `200` after the rollout.

## KEV tunnel monitoring

The KEV Cloudflare connector writes to journald on VM 100 under `cloudflared-kev`. The `public-projects` agent forwards those entries to VM 103, where the `cloudflared-kev` decoder selects them. Rule `100104` generates a level `3` alert for `Registered tunnel connection`.

On VM 103, the decoder is in `/var/ossec/etc/decoders/kev_tunnel_decoder.xml` and the rule is in `/var/ossec/etc/rules/kev_tunnel_rules.xml`.

A live connector registration triggered rule `100104` in Threat Hunting. The public KEV `/data/metadata.json` endpoint returned HTTP `200` after the test. For future checks, match the registration timestamp and connection ID in the journal to the alert for `public-projects`.

## KEV refresh monitoring

On VM 100, `kev-dashboard-refresh.service` writes JSON results to journald under the `kev-dashboard-refresh` tag. The `public-projects` agent forwards those journal entries to VM 103, where the `kev-dashboard-refresh` decoder parses the JSON. Rule `100103` generates a level `3` alert when `event` is `kev_dashboard.refresh` and `code` is `refresh_succeeded`.

On VM 103, the decoder is in `/var/ossec/etc/decoders/kev_refresh_decoder.xml` and the rule is in `/var/ossec/etc/rules/kev_refresh_rules.xml`.

- **Manual refresh verified.** A live manual refresh produced the rule `100103` success alert in Threat Hunting for `public-projects`.
- **Scheduled refresh verified.** The timer-triggered refresh fired rule `100103` at level `3` in Threat Hunting at `05:30:08` on `2026-12-16`.

For future checks, compare the scheduled run's journal timestamp and `release_id` with the `100103` alert in Threat Hunting.

## IoT VLAN 50 IDS pilot

Suricata runs in alert-only IDS mode on the OPNsense IoT interface for VLAN 50 (`10.10.50.0/24`). OPNsense forwards EVE JSON alerts from the `suricata` application at syslog level `info` to Wazuh VM 103 over TCP port `514`. [VLAN plan](../01_Network_Design/02_VLAN_and_Subnet_Plan.md) · [OPNsense IDS setup and EVE forwarding](https://docs.opnsense.org/manual/ips.html#general-setup)

The pilot setup uses `/var/ossec/etc/decoders/opnsense_suricata_decoder.xml` on VM 103 for the `opnsense-suricata` decoder and `/var/ossec/etc/rules/opnsense_iot_ids_pilot.xml` for rule `100105` at level `3`. The decoder parses the JSON payload of `suricata` syslog messages. The rule matches `event_type` of `alert` and the exact `IoT IDS pilot test` signature. [Wazuh JSON decoding](https://documentation.wazuh.com/4.14/user-manual/ruleset/decoders/json-decoder.html)

**Live alert verified.** OPNsense recorded the benign `IoT IDS pilot test` alert. A fresh test after the Wazuh manager restart appeared in Threat Hunting under rule `100105` at level `3`. To repeat the check, filter Threat Hunting on `rule.id: "100105"` and compare the event timestamp, Suricata signature ID and severity, and source and destination addresses with the corresponding OPNsense alert.

**Routed HTTPS verified.** A client on VLAN 50 made an HTTPS request to the public KEV `/data/metadata.json` endpoint and received HTTP `200`. The owner matched the `IoT IDS pilot test` alert in OPNsense and Wazuh Threat Hunting, where it appeared under rule `100105` at level `3`. The owner restored the original OPNsense pilot rule after the test.

**24-hour alert baseline verified.** From 15:00 on December 16 to 15:00 on December 17, 2026, OPNsense recorded five test alerts and zero routine alerts on VLAN 50. `IoT IDS pilot test` was the only enabled signature. The initial Threat Hunting searches for the selected window returned zero hits. A follow-up search around the OPNsense timestamp confirmed the routed KEV test under Wazuh rule `100105` at level `3`.

**December 18 isolated decoder and rule validation.** The owner confirmed the historical pilot matched rule `100105` at level `3` and validated the expected Suricata EVE fields. A synthetic event derived from the pilot with changed signature text parsed successfully in Wazuh Ruleset test but matched no alerting rule. This demonstrates a coverage gap for the tested sample, not a missed genuine ET Open/botcc event. At the time, deployment of the proposed general alert rule was deferred until the observation period and prerequisite checks concluded. See the [December 18 rule validation record](02_Suricata_Rule_Validation_2026-12-18.md) for the candidate, acceptance criteria and rollback.

Traffic switched directly between VLAN 50 devices may bypass the gateway sensor.

### ET Open/botcc observation review

In the December 22 review, the owner confirmed that VLAN 50 was in alert-only mode and `ET Open/botcc` was enabled and loaded. The feed showed a last update of December 19, 2026, and the Suricata log showed successful rule reloads. The temporary `IoT IDS expansion test` signature was disabled at the time of review.

OPNsense showed test alerts and zero genuine botcc detections in the logs reviewed on December 22. A seven-day Wazuh Threat Hunting search showed only the Suricata test alerts. The expansion test appeared in both OPNsense and Threat Hunting, where it matched rule `100106` at level `3`. December 23 screenshots resolve the event date as December 18, rather than the December 19 archived log selection date. The owner confirmed the rule is present in the manager's custom rules. The check of the manager's current `alerts.json` returned no Suricata matches.

The first genuine feed match is still pending. When OPNsense records one, compare the Suricata signature ID and timestamp with the corresponding Wazuh event. Rule `100106` is occupied and its actual scoped conditions are now documented below; preserve it and pilot rule `100105`. The December 22 resource assessment did not establish activation of `ET Open/compromised`; the December 23 feed screen confirms both botcc and compromised enabled with current update timestamps.

### December 23 rule and observation validation

The manager's custom rule files confirm `100105` matches the pilot signature and `100106` matches non-pilot alert events from the designated firewall source and monitored IoT interface. Both rules are level 3; the matching threshold is configured at level 3. The existing decoder parses Suricata JSON syslog. The operator reported a successful synthetic ET COMPROMISED-style positive test and all five negative controls behaved as expected. This supplements, rather than replaces, earlier live test evidence.

A widened December 16–23 Wazuh dashboard query returned five Suricata events (four pilot matches and one expansion match); the December 18 paired pilot/expansion records correlate with OPNsense. The reviewed archived OPNsense bucket contains seven test alerts; the more recent bucket shows no detections. No genuine feed match was identified. The absence of detections in the review is not proof of absence of threats or complete telemetry. Suricata reported 3,009,892 captured packets and zero drops in one pre-restart log summary; later capture counters reset and advanced following engine restart. The updated evidence is detailed in the [rule validation record](02_Suricata_Rule_Validation_2026-12-18.md).

## December 22 resource and retention baseline

The [read-only infrastructure resource assessment](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) recorded VM 103's 4 vCPUs, 8 GiB configured RAM and 100 GiB virtual boot disk. The guest reported approximately 4.5 GiB available RAM, 28% root filesystem usage, 99–100% CPU idle and no active swapping during a short sample. `wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard` and `filebeat` all reported `active`. This verifies the observed service states and capacity headroom, not alerting on a service failure or end-to-end ingestion completeness.

The single-node indexer was yellow with all 74 primary shards active, seven replica shards unassigned, no pending tasks, JVM heap at 56% and filesystem usage at 31%. All nine daily alert indices (December 14–22, with December 22 partial) were green and open, holding 6,033 indexed documents and approximately 17.2 MB of alert index storage. Excluding the incomplete current date, the observed mean was 702 documents and approximately 1.96 MB per index date; the earliest date may also be partial. These are general alert-index counts and sizes, not IDS-specific counts or a future capacity guarantee.

The ISM API returned zero policies and zero managed alert indices. Automated ISM retention/deletion is therefore not configured for the observed alert indices; alternative external/manual cleanup mechanisms were not assessed. Define an appropriate retention period and verify recovery before any deletion. Follow up separately on replica allocation reasons, Wazuh VM auto-start, off-host recovery and higher/longer workload capacity. No resource, index, detection, or retention settings were changed during baseline collection. The resource evidence is distinct from the detection observation review above; it does not establish genuine ET ingestion or authorization to deploy a new rule.

## File integrity monitoring

Set guest-specific targets for service configuration, deployment manifests, and sensitive system paths. Avoid recursive monitoring of large Nextcloud file stores, media libraries, or Wazuh index data unless capacity and noise are measured. Keep backup manifests and restores independently verifiable.

## Validation and remaining coverage

### Recorded pilot results

- [x] Verify the corrected manager-local hostname in new alerts.
- [x] Verify OPNsense filterlog delivery for an approved dashboard connection (rule 100100) and a VM 100 test sudo event (rule 5402).
- [x] Verify public-projects NGINX access alerts (rule 31101) and service-specific error pilots (100101 and 100102).
- [x] Verify KEV manual and scheduled refresh success ingestion (100103); a timer-triggered alert was recorded on December 16.
- [x] Verify KEV tunnel registration ingestion (100104) and post-test public HTTPS.
- [x] Verify OPNsense IoT IDS pilot alert ingestion (100105), including after a manager restart and during a routed client HTTPS check.
- [x] Verify the historical IDS pilot match and expected decoded EVE fields in isolated Ruleset test; confirm a synthetic non-pilot sample parses but matches no alerting rule.
- [x] Verify the IoT IDS expansion test in Wazuh (`100106`, level `3`) and review ET Open/botcc alert volume.
- [x] Record the normal-operation Wazuh CPU, RAM, disk, service state, indexer and alert volume/retention baseline (December 22; [assessment and provisional thresholds](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md)).
- [x] Inspect the active custom-rule conditions, confirm historical matches for both pilot and expansion signatures, and complete the operator-reported synthetic positive and five negative controls (December 23).
- [x] Archive Wazuh configuration; create an encrypted off-host VM backup containing it, verify its checksum and confirm the four services are active after backup (December 23; [backup validation](../06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md)).

The telemetry tests above verify specific paths and rule conditions; the separate resource assessment records current measurements. The marker-based rules are pilots, not comprehensive detection of all malicious requests, tunnel failures, or IDS events. The IoT sensor is alert-only, not evidence of inline prevention. No other VLAN's IDS coverage is implied.

### Pending validation

- [ ] Observe actual feed alerts, compare alert volume and scope, and validate any future rule expansion in an approved change window; preserve `100105` and `100106`.
- [ ] Failed SSH and application logins; alert quality and benign baselines.
- [ ] Blocked VLAN 81-to-Nextcloud/Servers/Management paths; distinguish permitted ingestion from forbidden SOC management access.
- [ ] Approved agent/syslog delivery from remaining VMs and OPNsense log categories.
- [ ] Correlate the first genuine ET Open/botcc detection in OPNsense with Wazuh by signature ID and timestamp.
- [ ] File integrity changes to selected configuration files.
- [ ] Docker lifecycle events, Wazuh service health, missing telemetry, failed refreshes, and tunnel interruption alerts.
- [ ] Verify independent extraction of the embedded configuration archive and test isolated SOC restoration, custom rule/decoder recovery, agent enrollment, and index-data recovery.
- [ ] Define and validate alert-index retention and recovery strategy; investigate the seven unassigned replica shards and confirm the intended Wazuh VM auto-start configuration. Capture per-VM CPU history and re-measure capacity after workload expansion. No immediate resource increase recommended from the observed baseline alone.

The [Attack Lab plan](../05_Attack_Lab_and_Detections/01_Attack_Lab_Plan.md) defines subsequent isolated tests; the [operations record](../06_Hardening_Backup_and_Operations/01_Hardening_Backup_and_Operations.md) tracks recovery and hardening.
