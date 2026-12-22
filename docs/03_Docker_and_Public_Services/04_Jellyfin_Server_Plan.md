# Jellyfin Server Plan

**Initial setup complete as of December 9, 2026.** The owner signed in from the wired ParrotOS workstation and skipped library setup. VM 102 was stopped while NAS storage is pending. The [December 22 infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) confirmed VM 102 remained stopped, with 2 vCPUs, 4 GiB RAM and a 32 GiB boot disk configured and automatic startup not enabled. Playback/transcoding capacity has not been measured.

## Purpose and placement

Jellyfin is installed in Ubuntu Server VM 102 (`media-services`) on VLAN 30. The VM retained its static `10.10.30.20/24` address after reboot. Docker Compose reported Jellyfin healthy with its web interface bound to `10.10.30.20` on TCP 8096. The intended playback path is limited to the application endpoint for approved Trusted and Media clients. Remote playback will be evaluated separately from the Nextcloud VPN.

| Component | Placement |
|---|---|
| Jellyfin container | Official `ghcr.io/jellyfin/jellyfin:latest` image pulled successfully at setup; installed version/digest not yet recorded for reproducible upgrades |
| Configuration, database, and cache | Persistent storage on the VM disk. Compose uses local directories under `~/jellyfin` for `/config` and `/cache`. |
| Media library | Empty. A NAS share will be mounted inside VM 102 and presented to Jellyfin as read-only. |
| Media clients | Initial admin login verified from ParrotOS on switch port 7. Approved Trusted VLAN 20 and Media VLAN 40 playback remain to be tested. |
| Logs | Forwarding to deployed Wazuh VM 103 on VLAN 70 is planned for Jellyfin; not yet evidenced |

The [deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the installer, firewall, image pull, and login checks.

## Security requirements

- Do not forward Jellyfin application ports from the WAN or publish it through the public-project tunnel.
- Evaluate a private VPN path if remote streaming is needed. Restrict administrative access to approved devices.
- Use strong accounts and avoid public guest accounts.
- Limit Media VLAN access to the Jellyfin service; block Media-to-Trusted and unrelated Server services.
- Keep the guest OS and Jellyfin updated, and monitor authentication and service errors.
- Measure transcoding performance and local cache use before adjusting VM resources for playback.

## Validation and recovery

Before resuming the VM, record the installed image version/digest, confirm the recorded allocations remain appropriate, and document the planned NAS mount/access boundary. Recheck the firewall policy after the setup-related DNS and package-update changes. After mounting the NAS share, verify that Jellyfin can read it and add the libraries. Configure Jellyfin startup to wait for the mounted share before scanning. Test approved local playback, blocked WAN and public-tunnel access, and denied cross-zone paths. If remote playback is added, test its private VPN path. Verify failed-login events after Jellyfin telemetry is onboarded to the deployed Wazuh instance. Back up Jellyfin configuration and metadata separately from replaceable media, and decide media backup scope before testing a restore.
