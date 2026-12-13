# Hosting costs over 12 and 24 months

[Decision brief](../README.md) · [Recovery →](08-disaster-recovery.md)

The two rack options cost the same in cash.  Either one requires approval for $18,000 in equipment and installation, plus $1,800 a month to keep it running.  Options I and II need little capital upfront.

Investor funding could put the monthly budget in one of two ranges: $500 to $1,500 or $1,500 to $5,000.  Investors have not committed to either range.

## Cash outlay

These December 2026 estimates are in USD.  Each row assumes a direct move to that option and includes the full purchase price in both periods.  The figures exclude salaries, financing, resale value, tax, and depreciation.  Add the bills for the old services for as long as the two systems overlap.

| Option | Upfront | Monthly | 12 months | 24 months |
| --- | ---: | ---: | ---: | ---: |
| I · Managed cloud | $0 | $600 | $7,200 | $14,400 |
| II · Self-managed rented compute | $0 | $400 | $4,800 | $9,600 |
| III · Sovereign infrastructure | $18,000 | $1,800 | $39,600 | $61,200 |
| IV · Automated sovereign platform | $18,000 | $1,800 | $39,600 | $61,200 |

Over 24 months, either rack option costs $51,600 more than option II.  At the expected scale, that difference is the price of owning the equipment and controlling the network.

## Engineering effort and total cost of ownership

The hours below are estimates pending measurement.  Setup covers shared sign-in, migration, automation, and the first recovery rehearsal.  The weekly estimates cover routine updates, access requests, monitoring, and backup checks, plus a share of scheduled maintenance.  A major incident or a difficult software migration would add hours.

| Option | Setup h | Routine h/week, baseline (range) | 12-month h | 24-month h | 12-month cost at $100/h | 24-month cost at $100/h |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| I | 10 | 3 (2 to 5) | 166 | 322 | $23,800 | $46,600 |
| II | 25 | 10 (10 to 20) | 545 | 1,065 | $59,300 | $116,100 |
| III | 40 | 20 (15 to 30) | 1,080 | 2,120 | $147,600 | $273,200 |
| IV | 60 | 5 (4 to 6) | 320 | 580 | $71,600 | $119,200 |

The totals use each option's weekly baseline.  For II, the model uses 10 hours, the low end of the 10 to 20-hour range.  For IV, it uses 5 hours, the midpoint of 4 to 6 hours.

The last two columns include the value of engineering time.  For salaried staff, this represents other work the team would defer, with no increase in payroll.  To recalculate the totals, replace $100/hour with the organization's hourly rate and use 52 or 104 weeks:

- `Cash = upfront + months × monthly`
- `Hours = setup + weeks × routine`
- `Total cost = cash + hours × internal hourly value`

The team has 5 to 10 hours a week for routine work.  Option I fits even at 5 hours.  Option II reaches the 10-hour limit at the low end and can exceed it by 10 hours.  Option III exceeds the limit by 10 hours at its baseline.  Option IV's estimate of 5 hours a week assumes someone on staff already knows how to operate Kubernetes.  At 40 combined hours a week, its 60 hours of setup would take a week and a half, excluding delivery delays.

### When does Talos earn back its setup time?

Option IV takes 20 more hours to set up than III.  Holding III at 20 hours a week, IV saves 14 to 16 hours a week and recovers the extra setup time during the second week of operation.  Both platforms can automate updates and restart containers.  When comparing time saved, include cluster upgrades, troubleshooting, backup tests, and training.

| Net time IV saves per week | Break-even | Net hours saved over 24 months |
| ---: | ---: | ---: |
| 0 h | Never | −20 |
| 14 h | 1.43 weeks | 1,436 |
| 15 h | 1.33 weeks | 1,540 |
| 16 h | 1.25 weeks | 1,644 |

To recover the extra setup time in 12 months, IV needs to save about 0.38 hours a week.  Over 24 months, the threshold drops to about 0.19 hours a week.  Time the tasks in the [platform comparison](06-automated-sovereign-platform.md) to check those estimates.  If releases are infrequent or cluster maintenance absorbs much of the time saved, III may cost less overall.

## What's in the monthly bill

All four estimates cover the same services for 50 to 500 concurrent users.  The model assumes one active location, no paid standby, about 250 GiB of public assets, 1 TiB/month of downloads, and 2 TB of retained backups.  The rack has more spare capacity than the rented machines in this comparison.  The engineering team still needs to measure actual usage and test performance.

| Monthly line | I | II | III | IV |
| --- | ---: | ---: | ---: | ---: |
| Common external services | $100 | $100 | $100 | $100 |
| Managed runtimes / rented VMs and balancing | $150 | $252 | N/A | N/A |
| Managed databases and cache | $155 | N/A | N/A | N/A |
| Managed identity | $100 | N/A | N/A | N/A |
| CI, registry, logs, private access, secrets, or rental contingency | $95 | $48 | N/A | N/A |
| Rack, power, and uplink | N/A | N/A | $1,400 | $1,400 |
| Independent console connectivity and remote hands allowance | N/A | N/A | $150 | $150 |
| Hardware maintenance and replacements reserve | N/A | N/A | $150 | $150 |
| Monthly budget | $600 | $400 | $1,800 | $1,800 |

Each option includes $100 a month for external services: $30 for edge services and domains, $25 for mail, $5 for asset storage, $15 for backups, and $25 for unexpected transfer or monitoring charges.  Storage costs depend on backup retention, how often data changes, and how much media users upload.  Keep the backup account and decryption keys independent of production.

### I. Managed services

Two $50 application units and two smaller $25 workers or services cover the runtime.  Allow roughly $61 each for two managed databases and $33 for cache and rounding.  Obtain quotes for managed sign-in and operations based on the actual number of monthly active users.  Check OIDC rights, connection limits, support for long chat sessions, and independent exports.  The estimate assumes the existing applications run on a managed platform and excludes commercial per-seat fees.

### II. Rented machines

The rental bill covers two 8 GiB application VMs at $48 each, one 16 GiB data VM at $96, two 4 GiB VMs at $24 each for operations and jobs, and a $12 load balancer.  Keep deployment credentials out of bot processes.  There's another $48 for hosted tools, mirror storage, or extra compute.

### III and IV. Equipment and installation

Both rack options use the same upfront budget.  Each item still needs a vendor quote.  The budget excludes a paid support contract.

| Purchase | Allowance |
| --- | ---: |
| Three servers with local SSDs and management controllers | $3,000 each |
| Storage appliance, drives, and 10GbE adapter | $4,000 |
| Switches, firewall, OOB access, and power distribution | $3,000 |
| Spares, shipping, and installation | $2,000 |

## Published prices

The estimates use the published prices below.  Before selecting a vendor, check the region, tax, contract term, support, power feeds, and transfer charges.

| Source | Reference used |
| --- | --- |
| [DigitalOcean application plans](https://docs.digitalocean.com/products/app-platform/details/pricing/) and [managed databases](https://www.digitalocean.com/pricing/managed-databases) | Shared application units cost $25 and $50.  An example 4 GiB database tier costs about $61.  Get a quote for the selected database engine. |
| [DigitalOcean VMs](https://www.digitalocean.com/pricing/droplets) and [regional load balancing](https://www.digitalocean.com/pricing/load-balancers) | $24 / $48 / $96 basic VMs; regional balancing starts at $12/month. |
| [Spaces](https://www.digitalocean.com/pricing/spaces-object-storage) and [Backblaze B2](https://www.backblaze.com/cloud-storage/pricing) | Spaces has a $5 asset plan.  B2 starts at $6.95/TB/month.  Check request and transfer charges before substituting S3 or another compatible service. |
| [Hurricane Electric](https://www.he.net/colocation.html) and [ColoCrossing](https://www.colocrossing.com/colocation/) | The advertised 42U racks cost $600 and $1,399/month under different terms.  The budget rounds up the higher price.  If the $600 offer meets the hosting requirements, it would save $19,200 over 24 months. |

Measure peak demand and replace the allowances with quotes before approving a purchase.  For the larger community, price each item again.  Ten times as many users won't multiply every bill by ten.  Licensing and transfer charges follow usage, while a rack may need more power or another server.
