# Omada Controller plan

## Project status

A separate management container on the Proxmox host is planned for central administration of the managed switch and AP. Adoption and deployment remain pending as of the [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md). Historical configuration evidence shows standalone administration; existing hypervisor or VM deployment is not evidence of Controller availability.

The proposed container belongs to the Management trust zone and is separate from the four persistent application VMs.

## Security boundary

| Endpoint role | Intended access |
|---|---|
| Management container | Controller administration and documented adoption connectivity |
| Managed switch and AP | Restricted management endpoints; production traffic remains independently segmented |
| Approved administrator | Controller UI through scoped management access |
| Wazuh | Future supported controller telemetry via scoped ingestion, after verification |

Do not give the Controller a public hostname, direct WAN forward, public tunnel route, or broad application-zone reachability. A separate management VPN would require its own approval and validation; the existing dedicated Nextcloud VPN does not authorize access to the Controller. Keep actual addresses, management ports and adoption settings private.

## Capacity and compatibility gate

The [December 22 infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) found normal-operation headroom on the Proxmox host. The media workload was stopped, and Controller-specific consumption and representative peak utilization were unmeasured. Size the proposed container based on measured host headroom, concurrent workload needs and the vendor requirements for the selected Controller release. Confirm OS and container compatibility before deployment. Running the Controller inside a management container is a lab design choice, not a claim of vendor-supported Proxmox LXC deployment.

## Build and recovery sequence

1. Reserve the management endpoint privately; verify connectivity without adding unnecessary management interfaces to application guests.
2. Back up standalone switch/AP configurations and verify administrative recovery before adoption.
3. Deploy the isolated container; confirm resource use and restrict its UI to approved sources.
4. Adopt devices individually and verify management access, wireless role mapping, uplink membership, client DHCP/DNS and representative firewall paths.
5. Export an independent Controller backup; record the configuration and selected version privately. Rehearse restoration and device reconnection before relying on this service for recovery.
6. Onboard relevant Controller events to SOC where supported; measure service health and confirm isolation after changes.

## References

- [Omada Controller user guide and backup/restore](https://support.omadanetworks.com/en/document/111217/)
- [Omada Software Controller Linux installation](https://support.omadanetworks.com/uk/document/13088/)
- [Omada Management VLAN guidance](https://support.omadanetworks.com/us/document/110372/)
