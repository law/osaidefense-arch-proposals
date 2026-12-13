# Hosting workshop

Goal: choose a hosting architecture for the next **12–24 months**.  Show executives a progression in operational control and resilience, with the cost of each step.  No option has been selected.  [Read the executive comparison](README.md).

Executives are concerned that a disputed copyright claim could lead a provider to suspend service.  For each step, identify who can still take a service offline, what the company can recover independently, and what additional work it takes on.  Treat provider suspension separately from hardware failure.

## Recovery standard

**Portability is the minimum; autonomy is the direction.**  Days of downtime are acceptable.  A continuously running backup environment is not required.  The named recovery priorities are the public website and chat or another coordination channel.  The exact recovery deadline remains open.

Test each candidate against loss of the primary hosting account, including administrative access.  Can operators obtain the deployment instructions, code, backups, and credentials independently, provision a replacement elsewhere, and restore public access and coordination?  Include the ability to sign in and change routing.  Identify any outside party whose cooperation is still essential.

### Recovery point objectives

| Data | Maximum acceptable loss |
| --- | --- |
| Website and infrastructure configuration | Preserve every approved change |
| Source repositories, identity and access records, supporter records, and email signups | 1 hour |
| Forum content | 6 hours |
| Chat history | 24 hours |
| Caches and reproducible build artifacts | Disposable |

Use independently controlled, encrypted backups and periodic restoration exercises in all four options.  Measure recovery points against copies accessible after account suspension.  Apply the stricter target to shared records: a supporter signup originating in the forum still has a one-hour target.

### Recovery arrangements

Both a separate account at the same provider (A) and a separate provider (B) are acceptable.  Use B as the comparison baseline: encrypted, immutable off-site copies with independently accessible recovery credentials, keys, and deployment definitions.  Show A as a lower-isolation alternative where operators can restore with the primary account disabled.  A provider-wide restriction could still affect both accounts.  Periodic offline copies (C) are a stretch goal, outside baseline costs.

## Identity

Prioritize OIDC sign-in for both forum and chat in the first phase of every option.  Check support in the deployed editions, permission to configure the community-operated chat service, and how existing accounts retain their history and roles when linked.

Target company-operated identity with native registration, optional external sign-in, federation to applications, and independent administrative recovery.  The managed-cloud option may use a managed identity provider only with a credible exit path.  Show how to preserve account mappings, recover access if credentials cannot be exported, and switch providers without losing application accounts.

## Access and trust boundaries

Start with one identity provider, separate administrative accounts, mandatory MFA for privileged access, and distinct network policies.  Move to independent community and infrastructure identity systems where justified.  Retain independent administrative recovery throughout.

| Zone | Scope |
| --- | --- |
| Public edge | Cloudflare, reverse proxies, and public ingress |
| Application | Website, forum, chat, and identity services |
| Data | Databases, caches, and persistent storage |
| Automation | Separate ordinary build runners from privileged deployment controllers.  Contributor code receives no production credentials. |
| Management | Routine private access to SSH and management APIs |
| Recovery/OOB | Independently accessible backups and recovery credentials; emergency hardware access on dedicated servers |

In technical diagrams, show data restoration and out-of-band (OOB) hardware access as separate paths under **Recovery/OOB**.  For rented hardware, identify provider console dependencies.  For company-controlled hardware, show a dedicated management network for remote console and power control that remains reachable when the production network or host OS fails.  A console cannot replace independent backups or restore access to a suspended provider account.

## Staffing

One or two designated engineers have **5–10 hours per week combined** for routine operations.  Occasional bursts of full-time engineering effort are available.  Show setup and peak demands such as upgrades and recovery separately from typical weekly work.  Flag any option that routinely needs more than the weekly allowance.

## Financial comparison

No spending ceiling has been set.  Investor funding could make **$500–1,500/month** or **$1,500–5,000/month** available, excluding salaries.  Neither range is committed.  Price each option for the same workload and identify which costs depend on funding.  Show upfront purchases, recurring expenses, and 12- and 24-month cash totals.  Report setup and ongoing engineering hours separately.

## Scale and growth

Design for **1,000–10,000 registered users and 50–500 peak concurrent users**.  For each option, show what changes to reach **10,000–100,000 registered users and 500–5,000 peak concurrent users**, including which changes require a migration.  These are planning scenarios, not measured traffic.  Assess anonymous website spikes separately from forum and chat activity.

## Starting point (as described)

- Today: website and email capture, forum, chat.  Keep Cloudflare at the edge in all four options.
- Immediate priority: shared OpenID Connect (OIDC) sign-in for forum and chat.  Also anticipated: persistent bots and CI runners.
- Longer term: company-controlled source hosting, protected deployments, private administration, and access management.

### Local evidence and production uncertainty

GitHub Pages hosts the website.  There is no standby site.  Cloudflare D1 stores live signups.  Vercel hosts the forum.  The Rocky Linux Foundation hosts Mattermost, and we can use Signal if chat is unavailable.

| Service | Evidence in [OSAIDefense/www](https://github.com/OSAIDefense/www) | What remains unverified |
| --- | --- | --- |
| Static website | [Deployment workflow](https://github.com/OSAIDefense/www/blob/main/.github/workflows/deploy.yml) publishes to GitHub Pages. | Which deployment last succeeded. |
| Email capture | [Forms configuration](https://github.com/OSAIDefense/www/blob/main/services/forms/cloudflare.config.ts) and [handler](https://github.com/OSAIDefense/www/blob/main/services/forms/src/index.ts) use a Cloudflare Worker and D1 (SQLite). | Whether both signup paths work after migration. |
| Editor sign-in | [Editor authentication](https://github.com/OSAIDefense/www/blob/main/services/editor-auth/cloudflare.config.ts) uses another Cloudflare Worker. | Whether the live editor uses it. |
| Forum and chat | [Forum data ingestion](https://github.com/OSAIDefense/www/blob/main/scripts/ingest/forum.mjs) and a [chat link](https://github.com/OSAIDefense/www/blob/main/src/site.config.ts) identify integrations. | Whether we can export our community's Mattermost data. |

For the comparison, distinguish Cloudflare's retained edge role from any application and storage services running there.  Count shared email data once when estimating migration work.

## Service ownership

All four options retain external DNS, CDN and DDoS protection, transactional email, object storage, and independent off-site backups.  Cloudflare remains the public edge.

| Service | I — Managed cloud | II — Self-managed compute | III and IV — Colocation |
| --- | --- | --- | --- |
| Identity, forum and chat, databases | Managed | Self-hosted | Self-hosted |
| Source control | GitHub | GitHub with independent mirror | Self-hosted |
| CI/CD | Managed | Hybrid | Self-hosted |
| Container registry | External | External | Self-hosted |
| Monitoring, logging, private access, and secrets management | Managed | Self-hosted | Self-hosted |

Every option still needs independently recoverable source and deployment configuration.  A managed service must meet the same recovery objectives as its self-hosted counterpart.

## Storage

For III and IV, use a dedicated shared storage appliance instead of operating a distributed storage cluster.  The [QNAP TS-873AeU-RP-4G](https://www.qnap.com/en/product/ts-873aeu-rp/specs/hardware) is a reference model.  Budget for drives and the optional 10GbE adapter.  Use iSCSI for block volumes and SMB for file shares.  Show Proxmox consuming storage in III and the [official QNAP CSI driver](https://github.com/qnap-dev/QNAP-CSI-PlugIn) provisioning volumes in IV.  The driver lists Talos 1.8+; check the selected Kubernetes and NAS versions together.

One appliance is a shared failure point.  Show which workloads stop if it fails.  Nearline capacity does not establish suitability for live databases; check write latency and recovery requirements before placing those volumes.

All four options may use replaceable object storage (Amazon S3 or Backblaze B2) for static assets and encrypted off-site backups.  Keep recovery access independent of the production account, including the keys needed to decrypt backups.

## Migration strategy

The current footprint is small and tightly constrained.  The team prefers a greenfield replacement or a destination-first build over investing in intermediate hosting platforms.

Prefer the existing forum and chat applications.  Consider replacing either if licensing, OIDC support, maintenance burden, or portability makes retention impractical.  Check whether the current chat operator can export the company's community data separately.  Assess account linking, permissions, history, and attachments before choosing a migration path.

Proposed combination: select one of the four destinations for the next 12–24 months, build it alongside the current services, and migrate directly.  The four levels illustrate increasing capabilities, not four required purchases or migrations.  Prioritize forum and chat sign-in in the chosen design.  Rehearse account linking, data restoration, cutover, and rollback before retiring the old environment.

## Candidates

| Option | Who runs the applications and infrastructure? |
| --- | --- |
| I — Managed cloud | Use commercial or free-tier managed services where practical. |
| II — Self-managed compute | Run selected services on rented machines.  The provider exposes network controls through APIs. |
| III — Sovereign infrastructure | Run containerized applications in Linux VMs on Proxmox VE, with Docker Compose or Podman and Ansible.  Operate the servers, switching, and firewalls in one colocated rack. |
| IV — Automated sovereign platform | Operate Talos Kubernetes on the same company-owned, colocated hardware footprint. |

### What to test in the comparison

- Show the reduced reliance on outside operators at each step alongside any new concentration of risk.  Compare the same workloads throughout.
- Separate initial engineering effort, recurring maintenance, and incident response.  Compare Talos with the preceding option on the same hardware so the effect of orchestration is visible.
- Test whether standardized deployments, automatic restarts, metrics-based scaling, and automated update proposals save enough operator time over 12–24 months to justify cluster setup and upkeep.  Account for capacity, stateful workloads, upgrades, and recovery.  A single rack remains a shared point of failure.

## First round

One decision at a time.  The count covers this round; answers may open follow-ups.

- [x] 1. Decision horizon: 12–24 months, with the same near-term services compared across options.
- [x] 2. Executive priorities: portability required, increasing autonomy preferred; days of downtime acceptable.
- [x] 3. Staffing: fractional operations with occasional full-time bursts.
- [x] 4. Budget: compare realistic costs, with investor funding as a scenario.
- [x] 5. Scale: growing community (B), with an expansion path to established community (C).
- [x] 6. Recovery: days of downtime acceptable, with data loss limits by record type.
- [x] 7. Sovereign identity with independent recovery; prioritize forum and chat sign-in immediately.
- [x] 8. Shared identity with segregated privileges initially; separate identity domains where justified.  Six trust zones including Recovery/OOB.
- [x] 9. Migration preference: greenfield replacement or destination-first build given the small existing footprint.

## Architecture definition

- [x] 10. III and IV share a single commercial colocation rack with company-owned servers, switches, and firewalls, provider-supplied upstream connectivity, and redundant power where available.  Loss of the rack or facility affects both options.
- [x] 11. III uses containerized virtualization.  Compare its automated provisioning and deployment with IV on equivalent hardware.
- [x] 12. Dedicated shared storage for III and IV; external object storage acceptable across all options.
- [x] 13. Agreed service ownership and retained external dependencies for all four options.
- [x] 14. Prefer retaining both applications, subject to identity, licensing, operational, and portability requirements.
- [x] 15. Separate backup account or provider accepted; offline copies are a stretch goal.

## Workshop milestones

- [x] Check the current setup against local project evidence.
- [x] Agree on a visual comparison: 11 local Mermaid diagrams.
- [x] Confirm the brief through the questions above.
- [x] Compare the four candidates and their trade-offs.
- [x] Review the proposed document structure and diagram inventory.
- [x] Write the agreed executive brief and Mermaid diagrams locally.
- [x] Check consistency, missing assumptions, and scope.
- [ ] Review the written comparison with the user.
- [ ] If a build is commissioned, plan the selected option separately.
