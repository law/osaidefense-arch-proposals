# Option IV: Automated sovereign platform

[Decision brief](../README.md) · [Costs and payback →](07-cost-comparison.md)

With Talos Linux and Kubernetes, services share a deployment process and the cluster automates more of the recovery work when a process or host fails.  Whether that automation offsets the extra setup time depends on release frequency and the time operators spend maintaining the cluster.

Option IV uses the same rack, servers, and storage as III.  Talos and Kubernetes run directly on the servers in place of the hypervisor and individual application VMs.  If the facility disconnects the rack, all three servers go offline.

The [cost estimate](07-cost-comparison.md) is $18,000 upfront and $1,800 a month.  The plan allows 60 hours for setup and 5 hours a week for routine maintenance, with an estimated range of 4 to 6 hours a week.

## Diagram 9. Talos on three servers

![Three Talos nodes run pods in one rack.  The release controller deploys workloads, CSI provisions QNAP volumes, and the autoscaler adjusts replicas.](images/09-talos-deployment.svg)

[View schematic](images/schematic/09-talos-deployment.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=7tmVve_V0xKB) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=OsmV77-GxLqT)

All three nodes run the Kubernetes control plane.  Explicitly allow application workloads on those nodes, reserve resources for the control plane, and spread replicas across machines.  Store control plane state on local disks and back it up separately.  Operators must be able to use the private management gateway and recovery kit even when the cluster, registry, and login service are down.

As in III, databases start on local SSDs with independent application backups.  Add replication if the workload warrants it.  The design doesn't require a distributed storage cluster.

Use the [official QNAP CSI driver](https://github.com/qnap-dev/QNAP-CSI-PlugIn) for workloads that need persistent volumes on the appliance.  QNAP lists support for Talos 1.8+.  Check that the chosen driver, Kubernetes version, QNAP firmware, and Talos iSCSI components work together.  Take a node offline and test whether its volume detaches and can safely attach to another node.

## Diagram 10. Rack access and Kubernetes permissions

![The rack firewall controls ingress.  A network plugin enforces pod policy.  The management VLAN gives operators access to Talos and Kubernetes APIs.](images/10-talos-access.svg)

[View schematic](images/schematic/10-talos-access.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=-tmVIfJIGqxi) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=QsmV-Mlfrz6X)

The firewall and VLANs separate networks in the rack.  Inside the cluster, namespace labels alone don't stop traffic.  Use a network plugin that enforces NetworkPolicy.  Deny traffic between namespaces by default and allow the specific connections applications, DNS, and monitoring need.  Limit service accounts and deployment rights to their assigned namespaces.  Administrators use the Talos management API instead of logging in to hosts over SSH.

## Which tasks get easier?

| Task | III: Proxmox and containers | IV: Talos and Kubernetes |
| --- | --- | --- |
| Restart a failed process | Container restart policies handle local failures. | Kubernetes checks health and replaces failed replicas.  It can move eligible workloads to another machine. |
| Publish a service | Ansible applies a Compose definition. | Services share deployment templates.  The controller reports rollout progress and corrects differences from the approved configuration. |
| Handle a surge | Add instances and adjust routing. | Configure an autoscaler for compatible workloads.  With the right adapter it can use CPU load, queue depth, or external metrics. |
| Update dependencies | Renovate can propose changes. | Renovate proposals for Helm releases and images can follow the same review, test, and rollout process. |
| Add capacity | Provision a host and move guests. | Enroll a prepared Talos node.  The scheduler places eligible workloads on it. |

Replicas use spare capacity on existing servers.  Once those servers reach capacity, operators must install and connect new equipment and enroll it in the cluster.  Operators also decide how the system sheds load.  For example, they can configure it to rate-limit or postpone bot jobs during a surge.

## Operator responsibilities

If one server fails, the other two can retain control plane quorum.  They need spare resources and access to the data before they can take over the work.  A database volume on the failed server's local disk stays there.

Losing the QNAP or the whole rack has the same consequences as in III.  Use exported definitions, replacement storage classes, and database backups to restore essential services elsewhere while the team arranges replacement equipment.

Watch how chat distributes messages and measure database writes, ingress, and storage load.  Add workers before demand consistently exceeds capacity.  If sessions tie users to a single application instance, move session state out of that instance before adding replicas.

The team reviews release proposals, investigates failed reconciliations, and checks spare capacity and backup age.  Schedule Talos, Kubernetes, network, and CSI upgrades together.  Keep a working release on hand and a separate procedure for reversing database migrations.

## Measuring the payoff

Time a routine release, a failed release, a node drain, and a restore on both platforms.  Include quarterly upgrades.  At 5 hours a week for IV and 20 for III, IV saves 15 hours a week.  At that rate, IV recovers the extra 20 hours of setup during the second week of operation.
