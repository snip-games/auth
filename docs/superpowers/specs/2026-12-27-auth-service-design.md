# Auth service design

Status: awaiting approval. The Railway side is in [infrastructure.md](../../infrastructure.md).

## Intent

One login shared by several web apps, run by us, built on Better Auth. App
developers must be able to run the same service locally.

**Goals**

- One account per person across every app, including apps on unrelated domains.
- Sign in with Google, Discord, or email and password.
- Several sign-in methods on one account, added and removed by the user.
- Test and production environments, with a manual promotion between them.
- An app developer gets working local auth with one command.

**Non-goals for v1:** roles and permissions inside apps, organizations/teams,
MFA, passkeys, magic links, third-party apps using our login, an admin UI.

**Failure even if it works:** someone gains access to another person's account
through linking; production runs something that was never in test; local dev
needs production secrets.

## Approaches

| Approach | Trade-off |
|---|---|
| **OpenID Connect provider (chosen)** | Works across any domains and with any OIDC library. Apps need a redirect flow and a registered client. |
| Shared session cookie | Simplest, and possible for apps under `snip.games`. But it excludes apps on other domains and on localhost, and sends the login cookie to every subdomain. |
| Better Auth inside each app | No central service, but no shared login either. |

## How sign-in works

The service lives at `https://auth.snip.games` (test: `https://auth-test.snip.games`).

1. An app sends the browser to `/oauth2/authorize` (authorization code + PKCE).
2. The auth service shows its login page, or continues if already signed in.
3. The browser returns to the app with a code. The app's server exchanges it for
   tokens and starts the app's own session.
4. APIs that receive access tokens verify them against the published JWKS.

Rules for apps:

- Identify users by the `sub` claim, never by email. Email can change.
- Apps with a server use a confidential client. Browser-only apps use a public
  client with PKCE.
- Our own apps skip the consent screen. A consent page still exists because the
  provider plugin requires one.
- App logout ends that app's session. "Sign out everywhere" also ends the auth
  service session through the OIDC end-session endpoint.

## Accounts and sign-in methods

A user has one primary email and any number of linked methods.

**Automatic linking.** Signing in with a new provider joins an existing account
only when the emails match *and* both sides have verified that email. This is
Better Auth's default. We do not list any provider in `trustedProviders`, since
that would skip the provider-side check.

**Linking by the user.** On `/account`, a signed-in user can:

- Connect Google or Discord, even with a different email
  (`accountLinking.allowDifferentEmails: true`). This setting affects only links
  started from a signed-in session, not automatic ones.
- Add a password if they signed up with Google or Discord. Better Auth exposes
  `setPassword` to server code only, so we add a small endpoint for it.
- Remove a method. Better Auth refuses to remove the last one.

Adding or removing a method requires a recent sign-in and sends a notice to the
primary email. Better Auth enforces recency for removal; we add it for connecting
a provider and adding a password.

**Cases to handle in the UI**

| Case | Result |
|---|---|
| Provider is already linked to another account | Refuse and explain. No account merging in v1. |
| Provider reports no email, or an unverified one | Refuse and suggest another method. |
| Email matches an account whose email is unverified | Refuse and offer to resend verification. |

**Passwords.** Email must be verified before first sign-in. Password reset ends
all other sessions. Sign-up and reset responses do not reveal whether an email is
registered. Rate limits are stored in Postgres so they survive restarts.

## Repository layout

A pnpm TypeScript monorepo.

```
apps/server        Hono + Better Auth + Drizzle; serves the API and the pages
apps/web           React + Vite: login, sign-up, verify, reset, consent, account
apps/example       Small app that signs in through the service; used by e2e tests
packages/client    Server-side helpers for apps: login, callback, token checks
clients/           Registered apps per environment (no secrets)
.railway/          Railway infrastructure as code
```

`apps/web` is built into the server image, so there is one origin and one thing
to deploy.

**Registered apps** live in `clients/`, are reviewed in PRs, and are synced to the
database before each deploy. Client secrets come from environment variables.
Self-service client registration is off.

**Email** goes through one interface with two implementations: Resend's HTTPS API
when deployed, SMTP to Mailpit locally. HTTPS matters because Railway disables
outbound SMTP below its Pro plan.

## Local development

Consuming apps copy a short Compose file that starts three containers: the
published auth image, Postgres, and Mailpit.

```
docker compose -f compose.auth.yml up
  auth     http://localhost:4000   users: alice@example.test, bob@example.test
  mail     http://localhost:8025   every email the service sends
```

- The default tag is `production`, so apps develop against what is live. Use
  `test` to try upcoming changes.
- Seeded users have a documented password. Google and Discord buttons appear only
  if you supply your own credentials.
- Seeding runs only with `AUTH_MODE=local`. The server refuses to start in that
  mode when it detects Railway.
- Apps can use the test environment instead. Better Auth rejects localhost
  redirects for `web` clients, so each app gets a separate `native` client for
  localhost. Those clients are never registered in production.

## Pipeline

```
PR      lint, types, unit, integration (real Postgres), e2e, image build
main    same checks -> build and push image -> deploy to test -> smoke test
                                                    |
                                         approval: `production`
                                                    |
                       deploy the same image digest -> smoke test
```

- Images go to GHCR for amd64 and arm64. Both environments deploy by digest, so
  production gets exactly the bytes that ran in test.
- Approval is a required reviewer on the GitHub `production` environment.
  Self-approval stays allowed while there is one maintainer.
- The production deploy token is a secret of that environment, so no job can read
  it before approval.
- A second, manually run workflow deploys an earlier digest, for rollback. It uses
  the same approval.
- The pipeline never confirms destructive infrastructure changes. A plan that
  would delete something fails and needs a person.
- Migrations run before the new version starts and must work with the previous
  version, otherwise rollback breaks. Removals take two releases.

The smoke test checks health, OIDC discovery, JWKS, and that an authorize request
reaches the login page.

## Testing

- **Integration:** every linking rule and refused case above, against Postgres.
- **E2E (Playwright, local Compose stack):** sign-up with email verification,
  password reset, app sign-in through `apps/example`, adding and removing methods.
  Google and Discord are replaced by a stub provider in CI.
- **Manual, once per environment:** real Google and Discord sign-in.

## Before opening to the public

Bot protection on sign-up, privacy policy and terms, account deletion, Google app
verification, and alerting. These are not in v1.

## Left to the builder

Page styling, exact library versions, token lifetimes (start from Better Auth
defaults), and test structure.
