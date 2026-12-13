# Restoring service after an account suspension

[Decision brief](../README.md) · [Cost model](07-cost-comparison.md)

Two operators should be able to restore the website and give the team a place to coordinate without signing in to the primary hosting account.  OSAI Defense can tolerate a few days of downtime but has set no firm recovery deadline.  Measure how long it takes to restore the website and chat separately before committing to a recovery time.

## Diagram 11. Recovery access during an outage

Save the recovery materials before an outage.  The numbered steps show how to restore service.  The dashed line marks the separate path to the hardware console.  Operators can use the console to troubleshoot a failed server, but it cannot restore a suspended account or reconnect a facility.

![Use independent credentials to publish the saved site, restore sign-in, and reopen chat before the forum.  Verify access externally and restart backups.  The console only helps with hardware faults.](images/11-disaster-recovery.svg)

[View schematic](images/schematic/11-disaster-recovery.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=~tmVUmcQnOJF) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=TsmVuxfSQli6)

## Where to keep the backups

| Arrangement | When to use it | What can go wrong |
| --- | --- | --- |
| A. Separate account with the same provider | Acceptable if a drill shows that operators retain access, billing control, and keys when the primary account closes.  Separate buckets in one account don't qualify. | The provider can restrict both accounts. |
| B. Separate provider | The budget assumes a different company holds the backups.  Encrypt the copies, lock the retention period, and administer them independently. | Operators can lose access to both providers if they rely on the same login, email account, or key holder. |
| C. Periodic offline copy | An optional extra for critical records, keys, and instructions.  Record when the copy was made and who holds it.  Verify that operators can read it. | An older offline copy alone can't meet the shorter data loss limits. |

The budget excludes standby servers.  Rehearse renting temporary capacity before an outage.  Keep an emergency contact list and agree on a communication channel independent of the usual chat and login systems.

Check that an operator can sign in to the domain registrar independently.  A copy of the DNS records alone does not grant permission to change nameservers.  If OSAI Defense loses control of the domain, share the temporary address through the agreed emergency channel.

## Data loss limits

The recovery point objective (RPO) sets the maximum acceptable loss of recent data, even if restoring service takes several days.  The proposed backup intervals leave time for transfers and retries.  Alert operators when the latest usable independent copy gets too old.  Check when the backup finished, since a start time alone does not confirm completion.

| Records | Agreed limit | How to back up and check the data |
| --- | --- | --- |
| Website and infrastructure configuration | Every approved change | Archive each release, its deployment definitions, and configuration before it goes live.  Check the release hashes and publish the saved site without rebuilding. |
| Source repositories | 1 hour | Mirror at least every 30 minutes, including tags, large files, and submodules.  Export repository permissions, pipeline settings, and required release artifacts separately. |
| Identity, roles, and access records | 1 hour | Export or send changes at least every 30 minutes.  Check local user mappings and revoked permissions.  Protect keys separately. |
| Supporters and signups | 1 hour | Copy changes at least every 30 minutes, including forum opt-ins.  Reconcile consent and unsubscribes before sending mail. |
| Forum content | 6 hours | Take a consistent snapshot or export every 3 hours.  Include the matching files.  Check posts, moderator permissions, and access to attachments. |
| Chat history | 24 hours | Export messages, membership, and attachments at least every 12 hours.  Check an existing private channel and post a test message. |
| Caches and reproducible build outputs | Disposable | Rebuild as needed.  Keep the emergency copy of the site and any releases unavailable elsewhere. |

The stricter limit applies when services share a record.  For example, the limit is six hours for forum posts but only one hour for mailing list signups made through the forum.

If a database grows too large for frequent exports, take a consistent base backup and keep the change logs the engine supports.  Test a restore through the full chain of logs.  Rule out any managed plan that can't produce independent copies often enough.

## Recovery procedure

1. The incident lead contacts the second operator outside company chat.  Identify which resources are unavailable: a host, storage appliance, account, facility, public edge, or login service.  Preserve the last good backups.  Use the independent admin login to check access to keys, DNS, and a way to pay for replacement hosting.
2. Publish the saved site on another object storage service.  Check the origin and TLS before redirecting traffic.  Disable forms that can't accept submissions.  Post instructions for reaching the team now, even if databases, CI, GitHub, or public data feeds are still down.
3. Use the saved definitions to set up a clean environment with private operator access.  Retrieve secrets from their separate store and replace any credentials that cannot be recovered.  Restore the identity service before enabling sign-in.  Check that revoked admin accounts and permissions stay revoked.
4. Bring chat back first.  Have a member and a moderator sign in, exchange messages, and check that they see only the history they're entitled to.  Restore forum records, forms, and files from compatible points in time.  Reconcile signups and opt-outs.  Keep the old and new systems from accepting conflicting writes.  Reconnect bots, deployment jobs, and editorial tools last.
5. Test public access from outside the replacement network.  Record the time to restore the website and chat separately.  Log the timestamps of recovered data, any missing records, manual work, operator hours, and cost.  Restart independent backups at the new location before closing the incident.

| Option | What to rehearse |
| --- | --- |
| I | Replace the runtime, databases, and identity provider.  Test how members verify their identities and reset accounts if credentials can't move. |
| II | Create replacement VMs and network rules with another vendor.  Restore from the mirror without the original registry or host console. |
| III | Use saved application definitions to start essential Linux guests or equivalent rented VMs.  Restore data without a Proxmox image or the QNAP. |
| IV | Build a compatible cluster from manifests and images stored outside the rack.  Replace the rack's ingress settings, storage classes, and secrets before restoring application data.  Keep cluster state snapshots for compatible rebuilds. |

## Proposed drill schedule

Before switching over and once a quarter afterward, restore a sample from each data tier in isolation.  Twice a year, rehearse losing the primary account.  Run that exercise without production credentials.  Test the rack console separately.

The drill fails if operators need the suspended account, exceed any data loss limit, or cannot restore member access.  Restoring a previously revoked privilege also fails the drill.
