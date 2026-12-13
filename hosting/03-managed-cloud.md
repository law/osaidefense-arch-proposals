# Option I: Managed cloud

[Decision brief](../README.md) · [Next: self-managed compute →](04-self-managed-compute.md)

Managed cloud suits a team with only a few hours a week for upkeep.  The provider runs the application platform, administers the databases, and handles sign-in.  OSAI Defense owns the code, supports members, and must be able to restore service if the provider closes the account.

The [estimate](07-cost-comparison.md) allows 10 hours for setup and 3 hours a week for upkeep, with a weekly range of 2 to 5 hours.  Equipment costs $0 upfront.  Services cost about $600 a month.

## Diagram 3. Where the applications run

![Cloudflare routes requests to a static origin or managed applications.  Recover database exports and account mappings independently.](images/03-managed-deployment.svg)

[View schematic](images/schematic/03-managed-deployment.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=AsmVlsIyi9.l) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=zsmVWp63kL--)

Chat needs connections that can stay open, and bots need workers that keep running between requests.  GitHub hosts the code and runs builds.  A protected release job publishes the site and services.

The SaaS provider patches the runtime.  OSAI Defense engineers choose application versions and manage database schema changes.  The forms endpoint must continue to accept forum opt-ins.  If the existing Worker can't provide an independent copy of signup data that's at most an hour old, budget for a move to a Worker service that can.

## Diagram 4. Access to managed services

![Service identities control private data access.  A suspended hosting account can also block the provider console.](images/04-managed-access.svg)

[View schematic](images/schematic/04-managed-access.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=NtmVO07ZOZkN) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=BsmVQRlsGYeo)

Private endpoints, service identities, and the provider's access rules separate applications from databases and administration.  Where the platform allows it, accept traffic at the origin only through the approved edge.  Use the provider's services for secrets and logs.

Test permissions using real roles.  The build job must not be able to deploy, and public requests must never reach a database.  Revoking an administrator's private access should leave member sign-in working.

## Can the data be restored elsewhere?

Request an export that works outside the provider's system.  Use it to restore a member's account and roles, a message with an attachment, and a supporter's decision to unsubscribe.  If the only backup is a snapshot inside the account or a bulk export takes too long, replace that service or choose option II.

The provider handles machine failures.  A managed database can still go offline, so check the provider's restore procedure for the proposed plan.  OSAI Defense staff handle two other failures:

- If the host suspends the account, the team could lose the console and its snapshots together.  Publish the saved site elsewhere, rebuild the runtime from exported definitions, and import the independent copies.
- If the identity provider suspends service, the applications may keep running while new sign-ins fail.  Transfer the account mappings to the replacement issuer, preserve local user IDs, and test account recovery.

## Routine work and growth

Each week, the team reviews bills and errors, updates dependencies, and checks exports and sign-in.  The team also rehearses recovery periodically.  Changing providers or database schemas usually requires a larger block of time.

As traffic grows, add application instances and database capacity.  Check how many connections the platform allows, how chat distributes messages, and what the vendors charge for active users and outbound traffic.  Unsupported protocols or export restrictions may indicate a need to move to another platform.
