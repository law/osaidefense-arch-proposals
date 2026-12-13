# Option II: Self-managed compute

[Decision brief](../README.md) · [Next: sovereign infrastructure →](05-sovereign-infrastructure.md)

OSAI Defense rents basic virtual machines (VMs) and controls the software and data storage on each one.  The provider controls the physical network, the account, and the rescue console.  If the provider suspends the account, operators must rebuild the services elsewhere using copies stored outside that account.

With $0 in equipment purchases and about $400 in monthly bills, most of the [cost](07-cost-comparison.md) is staff time.  Allow 25 hours for setup and 10 to 20 hours a week for routine maintenance.  Busier weeks can require twice the team's 10-hour weekly limit.

## Diagram 5. Rented virtual machines

![Applications and their shared data VM depend on one rental account.  Keep backups and a Git mirror elsewhere.](images/05-rented-deployment.svg)

[View schematic](images/schematic/05-rented-deployment.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=QtmVk0f6LxVD) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=EsmVFtlNYPg6)

The provider's API creates the VMs, assigns private addresses, and sets up security groups and a load balancer.  Ansible configures Linux and the containers.  Keeping these tasks separate lets operators reuse the application configuration when switching providers.

The engineering team runs the login service (Keycloak or authentik, for example), each application's database, and the forms service.  Monitoring, bots, and deployments each have a separate identity.

## Diagram 6. What the provider and the team can control

![Security groups and host rules restrict VM traffic.  Operators use private access with MFA.  The rescue console needs an active account.](images/06-rented-access.svg)

[View schematic](images/schematic/06-rented-access.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=UtmVcjWxJHUR) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=GsmVpyvCtL-7)

OSAI Defense operators cannot log in to the switches or configure VLANs directly.  They manage security groups or access control lists through the provider's API.  Use host firewalls to enforce any rules the provider can't apply between machines.

Keep release credentials out of bot processes.  The private release runner must reject arbitrary jobs from pull requests.  Give it just enough access to publish reviewed releases without an administrator's VPN session.

## Recovery after an account suspension

For the recovery drill, assume operators lose access to the machines, private network, and rescue consoles at the same time.  Start with an empty account at a different provider.  Recreate the network there, apply the same host configuration, and restore the public site, login, and chat.  Record every manual step involving network rules, images, storage, or DNS.  If any step still calls the original provider's API, the rebuild fails the portability test.

Losing GitHub or the registry calls for a different recovery.  Use the independent Git mirror, tested release images, and deployment instructions.  Save the release settings, issues, and secrets separately.  A Git mirror doesn't include them.

## Operating the VMs

Operators can rebuild a failed application VM from its definition.  A failure of the shared data VM affects several services at once.  Restore the database before restarting any service that writes to it.

As demand grows, move busy databases and the cache off the shared VM.  Improve disk performance and add replicas where the database supports them.  Before adding application hosts behind the load balancer, check how chat routes sessions and shares state between hosts.

Routine work includes patching Linux, the database engines, and the login service, reviewing access and alerts, and testing deployments and backups.  Set aside a longer block of engineering time for major database upgrades.
