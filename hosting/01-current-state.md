# Where services run today

[Decision brief](../README.md) · [Common architecture →](02-common-architecture.md)

GitHub Pages hosts the public website.  There is no standby site.  A Cloudflare Worker saves live signups to [Cloudflare D1](https://developers.cloudflare.com/d1/), a managed database service that supports SQLite queries.  Cloudflare runs the database servers.

Vercel hosts the forum.  The Rocky Linux Foundation hosts Mattermost.  If Mattermost is down, the team can coordinate recovery over Signal.

## Diagram 1. Current deployment

![GitHub Pages hosts the website with no standby.  Cloudflare D1 stores live signups.  Vercel hosts the forum.  The Rocky Linux Foundation hosts Mattermost.](images/01-current-services.svg)

[View schematic](images/schematic/01-current-services.svg) · [Edit illustration](https://lucid.app/lucidchart/afc68517-b186-404c-b902-e75247cc83e6/edit?pageId=0_0) · [Edit schematic](https://lucid.app/lucidchart/9f611f1e-c493-40c6-814b-87c9b8e40d70/edit?pageId=0_0)

## What to check before the move

| Project files | Current behavior | What to verify or save |
| --- | --- | --- |
| [Build and publish workflow](https://github.com/OSAIDefense/www/blob/main/.github/workflows/deploy.yml), [domain file](https://github.com/OSAIDefense/www/blob/main/public/CNAME) | GitHub Actions publishes to GitHub Pages on pushes to main, every six hours, and on request.  The static Astro build requires official data but can finish without the forum feed and several other feeds. | Identify the last successful deployment.  Save a working copy of the built site that can go live without fetching fresh data. |
| [Site configuration](https://github.com/OSAIDefense/www/blob/main/src/site.config.ts), [forms Worker](https://github.com/OSAIDefense/www/blob/main/services/forms/cloudflare.config.ts), [handler](https://github.com/OSAIDefense/www/blob/main/services/forms/src/index.ts) | A build setting tells the site where to send forms.  The Worker writes website submissions and forum opt-ins to D1. | Save the production endpoint and D1 database ID.  Test both signup paths after the move. |
| [Data schema](https://github.com/OSAIDefense/www/blob/main/services/forms/migrations/0001_init.sql) | One table holds individual submissions.  The mailing list has one record per email address. | Export both tables and reconcile them.  A list of addresses alone loses the history of consent and unsubscribes. |
| [Editor service](https://github.com/OSAIDefense/www/blob/main/services/editor-auth/cloudflare.config.ts), [web project notes](https://github.com/OSAIDefense/www/blob/main/README.md) | Editors sign in through a separate Worker that uses a SQLite-backed Durable Object. | Check who can publish if GitHub or Cloudflare goes down.  Moving the source repository also affects the editors. |
| [Forum ingestion](https://github.com/OSAIDefense/www/blob/main/scripts/ingest/forum.mjs), [chat link](https://github.com/OSAIDefense/www/blob/main/src/site.config.ts) | The site reads forum content and links to Mattermost. | Inventory the forum deployment on Vercel.  Ask the Rocky Linux Foundation for permission to export only the OSAI Defense community's Mattermost data, including files and membership. |

Moving the static files leaves signups, editorial access, and chat in place.  To keep signups working, the team must either keep the forms Worker and D1 running or replace them before switching traffic.
