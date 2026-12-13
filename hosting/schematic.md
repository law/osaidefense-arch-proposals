# Hosting architecture: schematic guide

[Decision brief](../README.md) · [Illustrated guide](illustrated.md) · [Open in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=0_0)

Follow the arrows from the system starting a connection to its destination.  In each access view, read across a row to find the control that permits that connection.  Deny other inter-zone traffic by default.

## 1. Where services run today

![GitHub Pages hosts the website with no standby.  Cloudflare D1 stores live signups.  Vercel hosts the forum.  The Rocky Linux Foundation hosts Mattermost.](images/schematic/01-current-services.svg)

[Read the details](01-current-state.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=0_0)

## 2. One signup endpoint and one member login

![The website and forum share the forms endpoint.  Forum and chat register as separate clients of one OIDC login.](images/schematic/02-shared-services.svg)

[Read the details](02-common-architecture.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=wsmVJ~I9hcNo)

## 3. Managed cloud · Deployment

![Cloudflare routes requests to a static origin or managed applications.  Recover database exports and account mappings independently.](images/schematic/03-managed-deployment.svg)

[Read the details](03-managed-cloud.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=zsmVWp63kL--)

## 4. Managed cloud · Access

![Service identities control private data access.  A suspended hosting account can also block the provider console.](images/schematic/04-managed-access.svg)

[Read the details](03-managed-cloud.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=BsmVQRlsGYeo)

## 5. Rented VMs · Deployment

![Applications and their shared data VM depend on one rental account.  Keep backups and a Git mirror elsewhere.](images/schematic/05-rented-deployment.svg)

[Read the details](04-self-managed-compute.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=EsmVFtlNYPg6)

## 6. Rented VMs · Access

![Security groups and host rules restrict VM traffic.  Operators use private access with MFA.  The rescue console needs an active account.](images/schematic/06-rented-access.svg)

[Read the details](04-self-managed-compute.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=GsmVpyvCtL-7)

## 7. Proxmox · Deployment

![Three Proxmox hosts share a rack.  Databases use local SSDs, while selected guest disks and shares depend on the QNAP.](images/schematic/07-proxmox-deployment.svg)

[Read the details](05-sovereign-infrastructure.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=JsmViRPhMM2G)

## 8. Proxmox · Access

![The storage VLAN carries disk traffic.  Operators administer guests and QNAP privately.  The out-of-band switch bypasses production routing.](images/schematic/08-proxmox-access.svg)

[Read the details](05-sovereign-infrastructure.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=LsmV-1gLe3RH)

## 9. Talos · Deployment

![Three Talos nodes run pods in one rack.  The release controller deploys workloads, CSI provisions QNAP volumes, and the autoscaler adjusts replicas.](images/schematic/09-talos-deployment.svg)

[Read the details](06-automated-sovereign-platform.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=OsmV77-GxLqT)

## 10. Talos · Access

![The rack firewall controls ingress.  A network plugin enforces pod policy.  The management VLAN gives operators access to Talos and Kubernetes APIs.](images/schematic/10-talos-access.svg)

[Read the details](06-automated-sovereign-platform.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=QsmV-Mlfrz6X)

## 11. Recovery without the original host

![Use independent credentials to publish the saved site, restore sign-in, and reopen chat before the forum.  Verify access externally and restart backups.  The console only helps with hardware faults.](images/schematic/11-disaster-recovery.svg)

[Read the details](08-disaster-recovery.md) · [Edit in Lucidchart](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=TsmVuxfSQli6)
