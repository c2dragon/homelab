# homelab

My home lab, built the way I'd do it at work: plan first and name things consistently.

## What's running

| Host | Role | Status |
|---|---|---|
| pve01 | Proxmox VE host | Running |
| DC-01 | Domain controller (AD DS, DNS) for `corp.internal` | Windows Server 2025 VM |
| CLIENT-01, CLIENT-02 | Windows 11 Pro clients | Next up |
| pve02 | Second Proxmox node | Planned |
| DC-02 | Second domain controller | Planned, on pve02 |

## Network

The lab sits on its own VLAN, separate from the rest of the network, behind a router that handles routing and firewall rules between segments.

## Roadmap

- [x] Install Proxmox
- [x] Build DC-01 and promote it (`corp.internal`)
- [x] Create OUs, users and security groups
- [ ] Join Windows 11 clients to the domain
- [ ] Group Policy practice, written as work tickets
- [ ] Add a second node and DC-02
- [ ] Backups (Proxmox Backup Server or Veeam)
