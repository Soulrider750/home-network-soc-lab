# Wazuh SOC Monitoring Plan

## Purpose and placement

Wazuh runs in the NucBox SOC VM (VM 103) on VLAN 70. The manager, indexer, dashboard, and supporting components run in that VM. The dashboard is reachable through approved management paths. Monitored systems use the required ingestion endpoints.

After correcting VM 103's hostname from `soz-wazuh` to `soc-wazuh`, new manager-local alerts showed `agent.name` as `soc-wazuh`.

Wazuh shares physical hardware with the services it monitors, so a NucBox outage affects both workloads and monitoring. Host-level logs and off-host backup evidence remain important.

## Log sources

| Source | Planned evidence |
|---|---|
| OPNsense | Inter-VLAN blocks, VPN connections, firewall policy changes, and Suricata IDS alerts starting with IoT VLAN 50 |
| Omada Controller, if log export is supported | Device adoption, administrator actions, and controller health |
| NucBox hypervisor | Host authentication, updates, VM lifecycle, and configuration changes |
| Public-projects VM | NGINX requests/errors, KEV refresh status, portfolio origin, tunnel health, Linux auth, Docker events |
| Nextcloud VM | Authentication, app errors, database/backup status, Linux auth, Docker events |
| Media/internal-services VM | Jellyfin authentication/playback errors, Linux auth, Docker events |
| SOC VM | Wazuh service health, storage, and administrator actions |
| Temporary Attack Lab | Approved exercise activity and resulting alerts |

Because the public tunnel is encrypted across the WAN, OPNsense cannot inspect individual HTTP requests inside it. Correlate NGINX, application, tunnel, and guest telemetry for public-site visibility.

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

Review alert volume before expanding coverage. Traffic switched directly between VLAN 50 devices may bypass the gateway sensor.

## File integrity monitoring

Set guest-specific targets for service configuration, deployment manifests, and sensitive system paths. Avoid recursive monitoring of large Nextcloud file stores, media libraries, or Wazuh index data unless capacity and noise are measured. Keep backup manifests and restores independently verifiable.

## Validation evidence

- Failed SSH and application logins.
- Blocked VLAN 81-to-Nextcloud/Servers/Management paths.
- Approved agent/syslog delivery from each VM and OPNsense.
- File integrity changes to selected configuration files.
- Docker lifecycle events and Wazuh service health.
- Off-host backup and isolated restore of SOC configuration.

Confirm Wazuh CPU, RAM, disk, and retention requirements against the actual NucBox before setting guest resources.
