# Option III: Sovereign infrastructure

[Decision brief](../README.md) · [Next: automated sovereign platform →](06-automated-sovereign-platform.md)

OSAI Defense owns the servers, disks, switches, and firewall in a colocated rack.  Operators can move applications and change network rules without using a rental provider's API.  The datacenter controls physical access to the rack, power, and internet connectivity.

The [estimated cost](07-cost-comparison.md) is $18,000 upfront and $1,800 a month.  Setup takes about 40 engineering hours.  Routine maintenance averages an estimated 20 hours a week, with a range of 15 to 30 hours.  Even the low end exceeds the team's 10-hour weekly limit.

## Diagram 7. Proxmox and Linux guests

![Three Proxmox hosts share a rack.  Databases use local SSDs, while selected guest disks and shares depend on the QNAP.](images/07-proxmox-deployment.svg)

[View schematic](images/schematic/07-proxmox-deployment.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=YtmV3GVUe3_N) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=JsmViRPhMM2G)

III and IV use the same equipment.  The estimate covers three servers with local SSDs and hardware management controllers, managed switches, a firewall, dedicated emergency access, and a shared storage appliance.  Use redundant power feeds where the facility offers them.  Before counting on failover, take one server out of service and check whether the other two can carry the priority workloads.

Ansible configures the hosts and guests.  Docker Compose or Podman handles application releases.  Start with local SSDs for databases sensitive to write latency.

The [QNAP appliance in the estimate](https://www.qnap.com/en/product/ts-873aeu-rp/specs/hardware) needs drives and the optional 10GbE adapter.  It provides selected VM disks over iSCSI and file shares over SMB.  Snapshots can shorten a restore.  Keep independent backups elsewhere in case the appliance fails.

## Diagram 8. Rack networks and emergency access

![The storage VLAN carries disk traffic.  Operators administer guests and QNAP privately.  The out-of-band switch bypasses production routing.](images/08-proxmox-access.svg)

[View schematic](images/schematic/08-proxmox-access.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=4tmVYu1NB.Us) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=LsmV-1gLe3RH)

Use explicit firewall rules for traffic between production VLANs.  Within the Data zone, only storage clients can reach the storage VLAN.  Administrators manage the QNAP through the Management network.

If the production firewall fails, operators lose access to any console VLAN behind it.  Keep the emergency gateway and out-of-band (OOB) switch independent of production routing and VMs.  Arrange a separate connection or buy console access from the datacenter.  Physical repairs require someone on site.

## Failures the team will handle

| Failure | Response |
| --- | --- |
| The facility disconnects the rack | The facility may delay the release of the equipment.  In the meantime, restore essential services on rented machines using off-site copies. |
| A server fails | Check the OOB console.  Before restarting a guest on another server, confirm that the new host can reach its shared disk and the failed host can no longer write to it.  For local disks, restore the data or use an existing replica if available. |
| The QNAP fails | Guests that use its disks stop, and file shares go offline.  Databases on local disks may keep running while applications that need shared files still fail.  Restore essential files to temporary storage or replace the appliance. |

## Staffing and expansion

The team maintains guest images, containers, hypervisors, switches, storage, and firmware, and keeps spares on hand.  Plan for periods of full-time work during hardware maintenance and major upgrades.

Before allocating more resources to a VM, moving guests, or adding servers, check power, rack space, uplink capacity, and disk latency.  Adding guests cannot increase throughput once the storage appliance reaches its limit.

Before placing an order, get written terms for power, connectivity, on-site help, and the release of OSAI Defense's equipment.  As part of acceptance testing, move a guest, restore a local disk, and demonstrate console access with the production network down.
