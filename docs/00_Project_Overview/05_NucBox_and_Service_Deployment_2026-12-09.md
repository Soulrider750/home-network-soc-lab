# Proxmox and Service Deployment — December 9, 2026

> Historical checkpoint. Wazuh deployment and further application validation followed in December; see the [latest checkpoint](08_Progress_and_Validation_2026-12-30.md).

Proxmox was running with a VLAN-aware bridge and restricted administration. The portfolio and CISA KEV dashboard moved into a dedicated public-projects VM, Nextcloud into a separate private application VM and Jellyfin into a third private service VM. The SOC VM and centralized network controller remained planned at this date. Docker Compose ran inside Linux guests.

| Workload | December 9 status |
|---|---|
| Public projects | Portfolio and KEV serving through separate outbound Cloudflare tunnels |
| Nextcloud | Approved local and dedicated VPN HTTPS verified |
| Jellyfin | Initial setup and private admin sign-in passed; paused pending NAS |
| SOC / Wazuh | Planned at this checkpoint; subsequently deployed |
| Omada Controller | Planned |

The Proxmox bridge was active, and HTTPS management from an approved client worked. Guest networking, DNS and agent setup were checked during deployment. The public-projects guest used verified key-only administration at setup; later temporary transfer access was removed and the listener disabled. Host restart behavior was not verified in this checkpoint.

## Public projects cutover

- Before cutover, network configurations were exported and two encrypted copies of prior deployment files, images and KEV data passed checksum verification. This was not a full host restore.
- The portfolio deployment was restored to the public-projects guest and reconnected to its existing tunnel. A local HTTP check and a subsequent guest reboot health check passed. A narrow clock-synchronization requirement was resolved.
- KEV was installed from a source release with persistent data. Manual refresh, healthy containers and public HTTPS passed. The refresh timer was enabled; the exact trigger of the December 9 feed retrieval was not established.
- Public sites returned successful HTTPS status. The December 11 release and December 16 scheduled refresh were documented later.

See the [public hosting plan](../03_Docker_and_Public_Services/02_NGINX_Reverse_Proxy_and_Public_Services.md).

## Private Nextcloud deployment

- Nextcloud, MariaDB, Redis and Caddy run in the private file-service guest. Application state is distinct from the dedicated external user-data filesystem. The data disk completed a full read scan with zero reported errors; reboot/remount and test-file checksum verification passed. Extended SMART qualification was not completed.
- Direct approved LAN HTTPS and a destination-specific OpenVPN route worked. The VPN initially connected while HTTPS timed out; a scoped TCP MSS adjustment restored successful HTTPS without establishing the root cause. Trust in the HTTPS proxy and VPN peer are separate.
- macOS and Android tests reached the private endpoint while connected to VPN and lost access when disconnected. Finder sync and opening a Mac-uploaded file on Android succeeded. Tests cover those paths, not complete denial testing.
- Background jobs, a maintenance window, and admin MFA were configured. A separate daily account used TOTP. A mimetype maintenance task cleared its warning; an existing file still opened.
- The owner reported a successful restore and separate backup copies; exact consistency and scope remain unverified. Automated backups were deferred. The later [backup checkpoint](../06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md) records a separate encrypted interim archive.

## Private Jellyfin setup

Initial DNS and package retrieval attempts encountered default deny. Narrow egress validation and a repository URI correction allowed installation without general unrestricted egress. Docker and a healthy Jellyfin container were confirmed. The operator completed setup and private admin sign-in; the media library was skipped and the guest stopped. NAS mounting, library creation, approved-client playback and remote access remained untested.

See the [Jellyfin plan](../03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md).

## Remaining work

At this historical checkpoint, broader cross-zone and Guest testing, SOC deployment, controller adoption, measured host restart behavior, scheduled refresh correlation, backup consistency, and media playback remained open. The [December 30 checkpoint](08_Progress_and_Validation_2026-12-30.md) supersedes current-status claims, not the original scope of these tests.
