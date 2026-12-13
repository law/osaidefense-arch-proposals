# What all four options need to support

[Decision brief](../README.md) · [First option →](03-managed-cloud.md)

Members should be able to sign in once for both the forum and chat.  Visitors should still be able to read the public website and sign up for updates.  OSAI Defense prefers to keep the existing forum and chat software if the current editions and licenses allow data migration and self-hosting.

The engineering team also needs somewhere to run persistent bots, host source code, and publish releases safely.  Administrators need private access during normal operations and a way to recover services when that access fails.

## Diagram 2. How the services work together

The arrows trace signups and sign-in.  Forum and chat keep their own application data, cache, and files.  Several data stores can share a server.  [Diagram 11](08-disaster-recovery.md) covers backups and emergency access.

![The website and forum share the forms endpoint.  Forum and chat register as separate clients of one OIDC login.](images/02-shared-services.svg)

[View schematic](images/schematic/02-shared-services.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=xsmVeBrAB1Za) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=wsmVJ~I9hcNo)

## Moving existing members to a shared login

First, check whether the current versions support OpenID Connect (OIDC) without modification and whether a license fee applies.  The chat operator must be able to configure a separate client for OSAI Defense.  If the shared host can't delegate sign-in, set up a dedicated Mattermost instance early in the migration.  Change products only if necessary to support single sign-on.

Use a login address the organization controls.  Members can register directly or sign in through an external provider.  Use OIDC for sign-in, with OAuth to limit what each client can do through the API.  Register forum and chat as separate clients so neither accesses the other's credentials.

When a member links accounts, require proof that they control both identities.  Matching email addresses aren't enough.  Record the verified issuer and subject alongside each application's existing user ID.  Check that a returning moderator can still see their posts, enter private channels, and moderate them.  Test a new signup and a revoked account too.

Before launch, try moving the accounts again.  Export the account mappings, groups, roles, and client settings.  If the provider won't export password hashes or multifactor authentication (MFA) enrollments, rehearse how members will verify their identities, reset passwords, and enroll again.  Operators need a separate login that works even if email or the identity service fails.

## Who runs what?

| Service | I | II | III and IV |
| --- | --- | --- | --- |
| Edge, DNS, transactional mail, asset storage, and off-site backups | External | External | External |
| Identity, forum, chat, databases, and cache | Managed hosting and data services | Company-run on rentals | Company-run in rack |
| Source and registry | GitHub and hosted registry | GitHub, independent mirror, and hosted registry | Company-run forge and registry |
| Build and deployment | Managed CI with protected release job | Hosted checks and private deployment runner | Isolated company-run build and release services |
| Monitoring, logs, private access, and secrets | Managed | Company-run | Company-run |

## Who can reach each service?

The six trust zones below describe who can talk to whom.  They apply even where VLANs aren't configurable directly.  In diagrams 4, 6, 8, and 10, arrows show permitted access or data flow.  Deny other traffic between zones by default.  Keep the backup service's access to production limited to what it needs for the transfer.

| Zone | Access rule |
| --- | --- |
| Public edge | Publish only the website, member applications, login, and required public endpoints.  Keep administration private. |
| Application | Give each application its own credentials and access only to its data.  Limit each bot's account to its assigned tasks. |
| Data | Only authorized clients can reach databases, caches, and storage.  Keep storage administration separate from disk traffic. |
| Automation | Keep contributor builds off the production network and withhold production secrets.  Only a protected job or controller can deploy a reviewed artifact to its assigned service. |
| Management | Require separate admin accounts, MFA, and private access.  Grant repository, deployment, support, and infrastructure permissions independently. |
| Recovery/OOB | Keep recovery credentials and backups independent of production.  Use an out-of-band (OOB) console to reach hardware if the host or production network fails. |

The service owner approves a person's role.  Group membership determines what that person can reach in the repositories, on the private network, and in each service.  Test what happens to active sessions and keys when someone gains, changes, or loses a role.  Review privileged access quarterly.

Start with one identity service and separate admin accounts.  Move staff to a separate identity system if public registration or community moderators could influence operator access.

## How much traffic to plan for

Plan for 1,000 to 10,000 registered users, with 50 to 500 online at once.  Registration counts alone are a poor measure of load.  Run a build and deployment while users sign in, read and post on the forum, connect and reconnect to chat, and interact with bots.  Measure response times, queue depth, database write latency, and memory use.  Test a surge of anonymous traffic to the cached website separately.

Each option describes how to grow to 10,000 to 100,000 registrations and 500 to 5,000 concurrent users.  Replay the workload with realistic attachments before expanding.  Identify whether the application or the database reaches capacity first.  Adding web servers won't speed up a saturated database.

## Switching over

Build the chosen system alongside the current one.  Rehearse an import of the community's data, compare records and permissions, and test a restore.

For the move, pause writes and copy the last changes.  Verify consent records and role mappings before switching traffic and reopening writes.  Keep the old system read-only until the team accepts the new one.

Until writes resume, operators can roll back by routing traffic to the old system.  Afterward, they must reconcile any new records before switching back.  Retire the old credentials and environment only after a successful restore.
