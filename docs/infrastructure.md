# Infrastructure plan

Status: awaiting approval. Nothing here has been created.

## Railway

One project, `auth`, with two environments. They share no data or secrets.

| | `test` | `production` |
|---|---|---|
| `auth` service | 1 replica, GHCR image by digest | 1 replica, same digest after approval |
| `postgres` | own instance and volume | own instance and volume, scheduled backups |
| URL | `https://auth-test.snip.games` | `https://auth.snip.games` |
| Deployed by | every merge to `main` | manual approval |

- **Source of truth:** `.railway/railway.ts`, applied by the pipeline with
  `railway config apply`. The image digest is passed in by the pipeline.
- **Before each deploy:** run migrations, then sync `clients/`.
- **Health check:** `/healthz`, which also checks the database.
- **Database access:** private network only.
- **DNS:** both hostnames are records under `snip.games`, pointing at the targets
  Railway gives when each custom domain is added. Cookies stay on the auth hostname
  and are not shared with other `snip.games` subdomains.
- **Email sender:** `no-reply@mail.snip.games`. A separate subdomain keeps its DNS
  records and sending reputation apart from any normal `snip.games` mail.
- **Plan:** Hobby or higher. It costs $5 a month including $5 of usage; usage past
  that is billed. Two always-on services and two databases may exceed it, so check
  real usage after the first week and set a spending limit.

## Variables per environment

| Variable | Source |
|---|---|
| `DATABASE_URL` | reference to that environment's Postgres |
| `BETTER_AUTH_URL` | the environment's public URL |
| `BETTER_AUTH_SECRET` | generated, different in each |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google Cloud, one OAuth client each |
| `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` | Discord, one application each |
| `RESEND_API_KEY`, `EMAIL_FROM` | Resend, one key each |
| `CLIENT_SECRET_<APP>` | generated per registered app |

Values are entered in Railway. The infrastructure file marks them as preserved, so
they never appear in this public repo.

## GitHub

- Environments `test` and `production`, each holding its own `RAILWAY_TOKEN`
  (a Railway project token, which is scoped to one environment).
- Required reviewer on `production`; both limited to the `main` branch.
- Branch protection on `main` requiring the PR checks.
- The GHCR package set to public, so Railway and developers can pull it without
  credentials.

## Setup order

**Owner**

1. Have access to edit DNS for `snip.games`.
2. Put the Railway workspace on the Hobby plan.
3. Create the Google and Discord OAuth apps, one per environment.
4. Create the Resend account and verify `mail.snip.games`.

**Build**

5. Build the service, local stack and PR checks. This needs none of the above.
6. Create the Railway project and both environments. *Confirm first.*
7. Add variables, DNS records and GitHub environments.
8. Deploy to test, then check real Google, Discord and email sign-in.
9. Promote to production. Test a rollback and a backup restore before real users.

## Verify during the build

- That a Railway project token can apply a changed image digest from CI. If not,
  the fallback is a direct call to Railway's API in the same job.
- That the test and production Postgres plans support the backup schedule we want.
