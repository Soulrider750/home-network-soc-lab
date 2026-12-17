# NucBox and Service Deployment — December 9, 2026

> Historical checkpoint as of December 9. The [December 17 progress and validation checkpoint](06_Progress_and_Validation_2026-12-17.md) records later KEV release, scheduled refresh, Wazuh, and IoT IDS progress. The status below is intentionally retained as of the original date.

Proxmox is running on the NucBox. The public portfolio and CISA Known Exploited Vulnerabilities (KEV) dashboard were moved to a VM on VLAN 81, and Nextcloud is serving approved local and VPN clients from a separate VM on VLAN 80. Jellyfin passed initial setup in a third VM on VLAN 30. This checkpoint follows the [Stage 3 network and SSID cutover](04_Stage_3_Completion_2026-09-23.md).

## Proxmox and service placement

Proxmox management stays on VLAN 10. The NucBox uses a VLAN-aware bridge on its Omada uplink. At cutover, VLAN 10 was untagged with PVID 10 on the NucBox port, and VLAN 81 was tagged on both the firewall and NucBox uplinks. Docker Compose runs inside the Linux guests.

| Workload | Placement | Status at this checkpoint |
|---|---|---|
| Public Projects | Ubuntu Server 24.04 VM 100, VLAN 81 | Portfolio and KEV dashboard serving through their own outbound Cloudflare Tunnel connectors |
| Nextcloud | Ubuntu Server 24.04 VM 101, VLAN 80 | Private HTTPS confirmed from Trusted and through the dedicated Nextcloud OpenVPN instance |
| Media/internal services | Ubuntu Server 24.04 VM 102, VLAN 30 | Jellyfin initialized and admin login verified. VM stopped pending NAS storage. |
| SOC | Planned VM on VLAN 70 | Wazuh and log onboarding remain planned |
| Omada Controller | Planned management container on VLAN 10 | Controller adoption remains planned |

During setup, the Proxmox bridge was active and administrative HTTPS worked from one approved Trusted client. The Public Projects guest was updated, and its QEMU guest agent and key-only SSH administration were verified. Nextcloud guest networking, DNS, and the guest agent passed installation checks. At installation, VM 100 had 4 vCPUs and VM 101 had 2 vCPUs. Each had 4 GiB of RAM and a 64 GiB virtual boot disk. Host restart recovery and current headroom still need a documented check.

On September 26, the owner reported that all three infrastructure management pages still opened from the admin device. The unused Attack Lab SSID was then removed and normal Wi-Fi still worked. VLAN 90 remains reserved for future lab use.

## Public projects cutover

- Before the October cutover, OPNsense and switch configuration were exported. Two encrypted copies of the prior site files, deployment configuration, Docker images, and KEV data passed checksum verification. Full-host recovery from those archives has yet to be tested.
- The portfolio was restored from its deployment files in VM 100 and reconnected to its existing tunnel. The site passed a local HTTP check and a subsequent health check after a guest reboot. A narrowly scoped outbound NTP rule restored guest clock synchronization.
- The KEV dashboard was installed from the `v0.9.1` source release in its own Compose project with a persistent Docker data volume. A fresh CISA feed pull populated the new deployment. Manual refresh, container health, and public HTTPS were verified. The KEV refresh timer was enabled and showed a next-run time.
- Each site uses its existing outbound Cloudflare Tunnel connector, with its own Compose project and origin. The tested public hostnames terminate at Cloudflare and reach the VM over those outbound connections.
- On December 9, both public sites returned HTTP 200 over HTTPS. The KEV metadata showed a December 9 feed retrieval. The trigger for that retrieval, the current deployed version, and VM start-at-boot behavior remain unverified at this checkpoint.

The [public hosting plan](../03_Docker_and_Public_Services/02_NGINX_Reverse_Proxy_and_Public_Services.md) covers the remaining isolation, logging, and recovery checks.

## Private Nextcloud deployment

- Nextcloud, MariaDB, Redis, and Caddy run in VM 101. The guest system and application state are on the internal SSD. A dedicated Toshiba drive holds user files. The drive completed a full read scan with zero reported errors. The project owner verified a write and read-back with matching checksums after a reboot and remount. The extended SMART self-test remains incomplete. Qualification of the separate Seagate USB drive remains unresolved.
- Direct HTTPS worked from Trusted VLAN 20. For off-LAN access, the rebuilt OPNsense OpenVPN instance advertises a route to the Nextcloud host only and permits TCP 443 to that endpoint. The VPN uses per-device credentials. Caddy HTTPS trust is configured separately from VPN certificate trust.
- The VPN initially connected while HTTPS timed out. Scoped TCP MSS normalization to 1120 restored access in testing. The underlying packet-loss cause remains unconfirmed. After removing old VPN entries, the owner repeated the off-LAN test on macOS and Android. Each device reached the HTTPS status endpoint with the VPN connected and lost access when it was disconnected. The endpoint tests cover those clients and paths. Broader WAN and cross-zone denial tests remain open.
- Background jobs ran through Cron, and an overnight maintenance window was configured. Two-factor authentication was enforced for the administrator group. A separate non-admin daily account uses TOTP. The mimetype maintenance task cleared the warning, and the existing test file still opened. Nextcloud Desktop appeared in macOS Finder, test-folder sync worked, and a file uploaded from the Mac opened on Android.
- An OPNsense configuration export was saved after VPN cleanup. The owner reported a tested Nextcloud restore and separate backup copies on a Mac and removable storage. The exact contents and scope of the restore are unrecorded here. Automated network backups are deferred.

See the [Nextcloud server plan](../03_Docker_and_Public_Services/03_Nextcloud_Server_Plan.md) for the deployed service layout and remaining validation.

## Private Jellyfin setup

- The owner checked VLAN 30 tagging and the OPNsense gateway before creating `media-services` as VM 102. VLAN 30 had no active DHCP range. Ubuntu was installed with static IPv4 `10.10.30.20/24` and retained the address after reboot.
- OPNsense Live View showed the initial DNS and outbound TCP 443 requests hitting the default deny rule. A scoped TCP 443 test to one Ubuntu mirror address passed. The installer mirror check passed after the repository alias was adjusted, and switching the installed APT source URI to HTTPS fixed the remaining update error.
- Docker Engine and Compose v2 worked in the guest. The official `ghcr.io/jellyfin/jellyfin:latest` image pulled successfully, and Docker reported a healthy container bound to `10.10.30.20:8096/tcp`. Compose keeps configuration and cache on the VM disk.
- The owner completed the setup wizard and signed in from the wired ParrotOS workstation on switch port 7. The media library was skipped, and the owner confirmed VM 102 was stopped. NAS access and playback remain untested.

See the [Jellyfin server plan](../03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md) for the access boundary and NAS follow-up.

## Remaining work

- **Jellyfin:** Mount the NAS share inside VM 102, grant Jellyfin read-only media access, and add the libraries. Verify playback for approved Trusted VLAN 20 and Media VLAN 40 clients and test the denied paths. Evaluate remote playback separately from the Nextcloud VPN.
- **SOC and network management:** Wazuh deployment, log onboarding, Omada Controller adoption, and controller recovery validation remain planned.
- **Operations and evidence:** Document Proxmox restart behavior and resource use, confirm the KEV scheduled run from service logs, record the Nextcloud backup scope and whether the OPNsense export includes the later Trusted-access rule, and finish the broader cross-zone, guest peer-isolation, logging, and recovery tests.
