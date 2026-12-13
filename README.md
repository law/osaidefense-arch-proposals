# Where should OSAI Defense host its services?

If a hosting provider suspends the account while investigating a disputed copyright claim, can OSAI Defense restore the website and give members a place to coordinate without access to that account?

**Recommendation: [Option IV, the automated sovereign platform](hosting/06-automated-sovereign-platform.md).**  Owning the servers and network gives OSAI Defense the most control over where its services run.  Kubernetes automates deployments and restarts failed applications.  As traffic grows, operators can run more copies of busy services across the existing servers.

**[Option II, self-managed compute](hosting/04-self-managed-compute.md), is the fallback if cost or hardware availability rules out IV.**  For about $400 a month with no equipment purchase, OSAI Defense retains control of its software, member accounts, and data.  The rental provider controls the hardware and network, so an account suspension could cut off access to every server at once.

The decision covers the next 12 to 24 months.  Before implementation begins, OSAI Defense needs to name the individuals responsible for privileged access and service restoration.

## Cost and responsibility

The [cost estimates](hosting/07-cost-comparison.md) are in USD.  The hours cover the whole team.

| Option | Main benefit | What can interrupt service | Upfront / monthly | Setup / weekly effort |
| --- | --- | --- | ---: | ---: |
| [I. Managed cloud](hosting/03-managed-cloud.md) | Fastest setup, least upkeep | Hosting or login suspension, limited exports | $0 / $600 | 10 h / 3 h |
| [II. Self-managed rented compute](hosting/04-self-managed-compute.md) | Control of sign-in, databases, and applications | Loss of the rental account or provider network | $0 / $400 | 25 h / 10 to 20 h |
| [III. Sovereign infrastructure](hosting/05-sovereign-infrastructure.md) | Ownership of servers, switches, and firewall, plus in-house source hosting | Loss of the facility, carrier, or shared storage | $18,000 / $1,800 | 40 h / 20 h |
| [IV. Automated sovereign platform](hosting/06-automated-sovereign-platform.md) | A common release process and automatic restarts across machines | The same risks as III, plus errors that affect the whole cluster | $18,000 / $1,800 | 60 h / 5 h |

Engineering has 5 to 10 hours a week for upkeep and can occasionally devote several consecutive days to infrastructure.  Option IV requires an estimated 5 hours a week, with a range of 4 to 6 hours.  Even at the low end, option II uses the full 10 hours available.  At the high end, it matches option III's estimate of 20 hours a week.

With a firm limit of 5 hours a week, option I fits across its full range.  Option IV fits at its baseline but may require an extra hour in busier weeks.  Option I's higher monthly fee compared with II reduces routine work but gives the provider more control.  That dependence makes regular disaster recovery and business continuity (DRBC) drills especially important.

Options III and IV give OSAI Defense control of the equipment and network.  If the team can reliably rebuild II elsewhere, the decision turns on whether that extra sovereignty justifies the added complexity.  Both options put all equipment in one facility.  Under IV, Kubernetes can restart a failed application on another machine in the rack and automate routine maintenance.  If the facility disconnects the rack, every machine goes offline.

Option III takes less time to set up but requires more manual work for maintenance, scaling, and recovery.  Option IV requires operators with Kubernetes experience or time to learn.  At the baseline estimates, IV saves 15 hours a week compared with III and [recovers its extra 20 hours of setup in about 1.33 weeks](hosting/07-cost-comparison.md#when-does-talos-earn-back-its-setup-time).

## Operational responsibilities

| Situation | I | II | III | IV |
| --- | --- | --- | --- | --- |
| Provider suspends service | Set up replacement services and import accounts and data | Rebuild virtual machines (VMs) with another provider | Restore essential services on rented machines if the facility cuts access | As in III, reuse the application definitions and change storage and incoming traffic routes |
| One machine fails | Check data availability while the provider replaces capacity | Rebuild the affected VM | Restart VMs on surviving machines if their disks are accessible | Check that workloads have the capacity and storage they need to restart automatically |
| Routine releases | Use the provider's pipelines | Maintain the host inventory and release process | As in II, plus maintain hardware and hypervisors | Maintain the cluster and shared deployment rules |
| Biggest unknown | Can members keep their accounts after a provider change? | Can the available staff repeat the rebuild? | Can OSAI Defense commit to the rack and recover from storage failure? | How much staff time will automation save? |

## Before committing

Start with OpenID Connect for shared sign-in and OAuth for API access.  Confirm that OSAI Defense has the right to export its community's chat data.  Have an existing member use the same login for the forum and chat, then verify that both services retain the member's history and roles.

Run a [recovery drill](hosting/08-disaster-recovery.md) without access to the old hosting account.  Rule out any option that can't restore the required data within the allotted time.  All four rely on external DNS, Cloudflare, email delivery, object storage, and off-site backups.  Assign a directly responsible individual (DRI) to each service.  Each DRI should document and test how to replace that service.

## Supporting documents

[Illustrated architecture guide](hosting/illustrated.md) · [Network and access schematics](hosting/schematic.md)

[Current setup](hosting/01-current-state.md) and [shared architecture](hosting/02-common-architecture.md) describe the services.  Each option above has a deployment diagram and an access diagram.  The [cost model](hosting/07-cost-comparison.md) and [recovery exercise](hosting/08-disaster-recovery.md) apply the same assumptions to all four.

[Workshop decisions](hosting-workshop.md) | [Glossary](GLOSSARY.md) | [Diagram research](hosting-diagram-research.md)
