# Chimcare OS architecture

This document records the technology choices for Chimcare OS and the reason
for each one. It also lists what is still open and how the repository is laid
out.

> **Nothing here is set in stone.** Any part of this document can be
> changed, added to, or removed as we learn more while building. The only
> rule: **every change must be confirmed with Mendy first.** When a change is
> agreed, update this document in the same pull request as the code.

Decisions recorded: December 24, 2026.

## Summary

| Area | Choice |
| --- | --- |
| Database | PostgreSQL on PlanetScale, reached through Cloudflare Hyperdrive |
| Server | Cloudflare Workers |
| Infrastructure as code | Alchemy v2 (no Wrangler; the `cf` CLI only where a CLI is needed) |
| Backend language and framework | TypeScript with Effect (latest version; release candidates are acceptable) |
| API | One `effect/http-api` contract: handlers, OpenAPI document, typed client, MCP tools |
| API docs | Scalar API Reference (open source), served from the OpenAPI document |
| Schemas | Effect Schema everywhere (no Zod) |
| Database access | Drizzle with its Effect binding (`drizzle-orm/effect-postgres`) |
| Background work | Runmill: jobs, schedules, and durable workflows |
| Authentication | Better Auth and its plugins |
| Authorization | Permission-based, with dynamic roles |
| Org separation | `org_id` on every row, with Postgres row-level security as a second lock |
| IDs | Tagged IDs, such as `org_…` and `job_…` |
| Web app | React SPA: Vite, TanStack Router, TanStack DB |
| UI components | `@mendylanda/ui`, `@mendylanda/sheet-silk` and Silk first; shadcn/ui (Base UI variant) for the rest |
| Mobile app | Expo (React Native) with EAS builds |
| Client data layer | TanStack DB on web and mobile, with offline writes on mobile |
| Monorepo | Bun workspaces with Turborepo |
| Incoming calls | AirCall (existing) |
| Technicians' outgoing calls and SMS | Telnyx |
| Email | AWS SES |
| Maps | Google Maps Platform (recommended, not yet confirmed) |
| PDFs | HTML templates rendered on Cloudflare |
| AI | Cloudflare AI Gateway, with a model chosen per task |
| Product analytics and errors | PostHog |
| Payments | Not decided |

## Decisions

### Database: PostgreSQL on PlanetScale

- The database is PostgreSQL, hosted on PlanetScale.
- Workers connect to it through Cloudflare Hyperdrive, which pools connections.
- PlanetScale and Hyperdrive have an official integration, and PlanetScale
  usage can be billed through the Cloudflare account.
- Any feature that needs special Postgres server setup, such as logical
  replication for a sync engine, is out. PlanetScale does not give that
  control, and we do not want to depend on it.

### Organizations and tenancy

- The **organization** is the top entity. Every row that belongs to an
  organization has an `org_id`.
- We say "organization", not "company", because an organization can be
  many things: a company, a franchise, a brand, or a region.
- How the structure under an organization is standardized is not decided yet.
  This covers parent and franchise relationships, regions, and brands. See
  [Open questions](#open-questions).

### Row-level security, for org separation only

The application layer enforces access, as usual. Postgres row-level security
(RLS) is added for one job only: making sure one organization can never read
or change another organization's data. It is a second lock. If a query ever
forgets to filter by `org_id`, Postgres refuses it. That query could be a
generated MCP tool, a report, an AI feature or a background job.

> **Do not rely on RLS.** We use it now, but we may drop it later, for
> example if its cost turns out not to be worth it. **Every query must filter
> by `org_id` on its own**, exactly as if RLS did not exist. RLS only catches
> mistakes. Removing it should never change what any query returns.

How it works:

- Each table with an `org_id` has one policy:
  `org_id = current_setting('app.org_id')`. The policies are defined in the
  Drizzle schema and created by migrations.
- Every request runs inside a transaction that first sets the organization
  with `set_config('app.org_id', <org id>, true)`. The `true` makes the
  setting last only until the transaction ends. This matters because
  Hyperdrive reuses connections across requests, so a session-level setting
  could leak into another organization's request.
- The Effect database layer sets the organization automatically from the
  authenticated request. Handlers never do it themselves.
- There are two database roles:
  - PlanetScale's default `postgres` role skips RLS. It runs migrations only.
  - The Worker connects through Hyperdrive as a restricted role that cannot
    skip RLS. A migration creates this role.
- Hyperdrive's query cache is turned off for the application connection. The
  cache keys on the SQL text, which does not include the organization because
  RLS applies it invisibly, so a cached result could be served to the wrong
  organization.
- A CI check fails if a table has an `org_id` column but no policy.
- Background jobs that work across organizations set the organization for
  each one in turn. A separate admin connection is used only for the rare job
  that truly needs every organization at once.

Everything else stays in the application layer. That includes roles and
permissions, "own" versus "org" scope (for example, a technician seeing only
their own jobs), and field rules (for example, who may change dates or
statuses).

### Tagged IDs

- IDs carry a type prefix, in the style of Stripe IDs: `org_…`, `job_…`,
  `cus_…`, and so on.
- The random part is time-sortable, like UUIDv7 encoded in base32, following
  the TypeID format. Sortable IDs keep Postgres indexes efficient.
- Clients can create IDs themselves. The mobile app needs this to create
  records while offline.
- Store the full tagged string as `text`.

### Authorization: everything is a permission

- **Every action is a named permission** from day one, such as `job:read`,
  `job:schedule.update`, `job:status.update`, `payment:refund` or
  `commission:read`.
- Some permissions also have a **scope**:
  - **own**: records assigned to the user.
  - **org**: everything in the organization.

  For example, a technician has `job:read` with "own" scope, and the office
  has `job:read` with "org" scope.
- **The list of permissions is defined in code**, in `packages/permissions`.
- **Roles are data.** An organization can create roles, name them, and assign
  any permissions to them.
- **Preset roles are a convenience only.** Examples are Owner, Office,
  Dispatcher, Technician, Crew and Subcontractor. They are copied into each
  new organization from templates and then behave exactly like custom roles,
  so they can be edited.
- **Each API endpoint declares the permission it needs** in the API
  contract. One middleware enforces it. The REST API, the MCP tools and the
  OpenAPI document all follow it automatically, and the OpenAPI document
  shows each endpoint's required permission.
- The web and mobile apps receive the user's effective permissions so they
  can hide what the user cannot do. The server is always what enforces them.
- Storage: Better Auth's organization plugin offers dynamic access control,
  with roles stored per organization in the database. Two things need
  checking before we rely on it:
  - whether a member can hold more than one role;
  - whether the own/org scope fits its model.

  If either does not fit, we keep role tables ourselves and use Better Auth
  only for organizations, members and invitations.

### Authentication: Better Auth

- Better Auth handles sign-in, sessions, organizations, members,
  invitations and two-factor authentication, and it supports Expo.
- It runs on Workers with Postgres and has a large plugin ecosystem.
- It serves its own routes at `/api/auth/*`, next to the Effect API.
- An Effect middleware reads the Better Auth session and provides the
  current user and `org_id` to every handler.

### Backend: Effect

We use the latest Effect version (4.x at the time of writing). Release
candidates are acceptable when they are needed.

- **One API contract.** Every endpoint is defined once in `effect/http-api`,
  with its inputs, outputs, errors and required permission. From that single
  definition we get:
  - the server handlers on Workers;
  - the OpenAPI document;
  - a typed client, used by the web and mobile apps (through TanStack DB);
  - the MCP tools.
- **Effect Schema instead of Zod.** It follows the Standard Schema format,
  which TanStack DB accepts, so the same schemas validate data on the server,
  on the web and on mobile.
- **Typed errors.** Errors such as "not found", "not allowed" or "Workiz rate
  limit" are part of each endpoint's type. Clients must handle them, and they
  appear in the OpenAPI document.
- **Services as layers.** Each outside service is an Effect service: the
  database, Telnyx, AirCall, SES, maps, AI Gateway, storage, PDFs, Workiz and
  later payments. Tests replace them with fakes.
- **Effect only on the server and in shared packages.** React components stay
  plain. TanStack DB already manages their data, and they reach Effect only
  through the typed client.

### OpenAPI

- The OpenAPI 3.1 document is generated by the built-in
  `OpenApi.fromApi(api)` in `effect/http-api`. It reads the endpoints,
  schemas, errors, security and annotations.
- Annotations such as `Title`, `Description`, `Summary`, `Identifier`,
  `Deprecated` and `Exclude` control how it reads. `Exclude` hides internal
  endpoints.
- It is served at `/openapi.json`.
- **The API docs page uses Scalar's open-source API Reference** (MIT
  license). Effect's built-in `HttpApiScalar` module serves it at `/api/docs`
  and renders the same OpenAPI document, so the docs always match the API.
  We host it ourselves and use only the open-source part, with no Scalar
  account or paid features.
- The generated `openapi.json` is checked into the repository, and CI fails if
  it is out of date. Every API change then shows up as a diff in review.
- Note: the `OpenApi` module is marked unstable in Effect 4, so its API may
  change in a minor release.

### MCP server

- The MCP server uses `McpServer` from `effect/ai` in
  `layerHttpRequestScoped` mode, where each request runs its own server. This
  mode fits Workers.
- It supports the current stateless MCP protocol (2026-07-28). Older clients
  that need sessions are not supported.
- **The tools are generated from the API contract.** Effect does not do this
  for us, so we write a small bridge with `McpServer.registerToolSource`:
  - `list` walks the contract and returns one tool per endpoint, with its
    input schema and description.
  - `call` builds an in-process request and passes it to the same handler the
    REST API uses, with the caller's authentication. Validation, permissions
    and org separation therefore work exactly as they do over REST.
  - An annotation hides endpoints that would make poor tools.
- **We start with generated tools only.** Hand-written tools for common
  questions, built with `Tool.make` and calling the same services, will be
  added later as real needs come up.

### Database access: Drizzle

- Drizzle owns the schema, relations, migrations and RLS policies.
- Queries run through Drizzle's Effect binding, `drizzle-orm/effect-postgres`.
  It runs on top of `@effect/sql-pg` and returns typed Effect errors.
- The Effect v4 binding is in Drizzle's 1.0 release-candidate line. rc.4 was
  broken with Effect 4.0, so use rc.5 or later, and pin exact versions so the
  versions Drizzle expects match the installed Effect and `@effect/sql-pg`.

### Background work: Runmill

- [Runmill](https://github.com/appflare/runmill) (npm: `runmill`) runs
  background jobs, schedules and durable workflows inside our Cloudflare
  account, on Durable Objects. It works well with Effect.
- It handles:
  - the Workiz two-way sync and the data import;
  - automations;
  - scheduled alerts, such as a daily alert when booked jobs fall below a
    threshold;
  - webhook follow-up work.
- Side effects, such as sending email, charging cards and writing to the
  database, go inside `step.do` so that they are not repeated when a run is
  replayed.
- Task payloads use Effect Schema, which Runmill accepts as Standard Schema.
- Runmill is pre-release. It is our own project, so we fix what we run into.
- Any issues / suggestions that we encounter as we go should be posted as an issue to
  the runmill repo, it is maintained by us and usually the bug/feat will be 
  fixed/implemented quickly. 

### Infrastructure: Alchemy v2

- All infrastructure is defined in TypeScript with Alchemy v2, in the same
  repository:
  - the Worker;
  - Hyperdrive;
  - storage (R2);
  - the PlanetScale database and its branches;
  - DNS for `os.chimcare.com`;
  - SES, through Alchemy's AWS provider.
- We do not use Wrangler. Where a CLI is needed, we use Cloudflare's newer
  `cf` CLI.
- Use the latest Alchemy version. Release candidates and betas are acceptable
  when needed.
- All accounts and services are in Chimcare's name.

### Web app (office)

- A React single-page app built with:
  - Vite;
  - TanStack Router;
  - TanStack DB for data;
  - the UI component libraries listed under [UI components](#ui-components).
- It is a signed-in tool, so server-side rendering adds little.
- The API Worker serves its static files at `os.chimcare.com`. Sharing one
  domain with the API and auth keeps Better Auth's cookies simple.

### UI components

- If `@mendylanda/ui` has a component you need, use it.
- For sheets, use `@mendylanda/sheet-silk` (read its README after
  installing). Don't use `@mendylanda/ui/sheet`.
- For any other component Silk (`@silk-hq/components`) has, use Silk before
  anything else.
- We hold a commercial Silk license. Pass `license="commercial"` wherever
  Silk asks for one.
- For everything those libraries don't cover, which is a lot, use shadcn/ui
  (the Base UI variant).
- Install from GitHub Packages: commit an `.npmrc` containing only
  `@mendylanda:registry=https://npm.pkg.github.com`, and in CI write the
  `GH_PACKAGES_TOKEN` secret to `~/.npmrc` before installing.

### Mobile app (technicians)

- Expo, with EAS for store builds and over-the-air updates.
- A development build, not Expo Go, because Tap to Pay, background location
  and other native modules need it. we may use a different arch, to be 
  decided when building the mobile app, see
  https://github.com/pingdotgg/t3code/tree/main/apps/mobile-nitro

### Client data layer and offline: TanStack DB everywhere

- **One data layer for both apps.** The web and mobile apps both use
  TanStack DB. The collection definitions and mutation functions live in
  `packages/collections` and are shared.
- **Why TanStack DB:**
  - live queries across collections;
  - instant optimistic updates, rolled back if the server rejects them;
  - it talks to our own API, with no special backend or Postgres setup.
- **Reads.** Collections load from our API, including a "changes since
  version N" endpoint for each organization. On mobile they are saved to
  SQLite, so a technician's jobs open without signal.
- **Writes offline.** `@tanstack/offline-transactions` keeps a saved queue of
  changes, retries them when the signal returns, and sends an idempotency key
  with each change so that a change sent twice is applied once.
- **Photos.** Photos upload through a separate queue, directly to storage.
- **Scope.** Offline covers a technician's working set, not the whole
  database: today's and upcoming jobs, inspections, estimates and photos.
  Offline is best effort, and should never be at the expense of normal use.
- **Payments need a connection** and cannot be taken offline. That is a limit
  of card processing, not of our code.
- **Status.** TanStack DB is at its 1.0 release candidate. We start on the
  release candidate directly so that no migration is needed later.
- **Ruled out.** PowerSync, ElectricSQL and Zero each need logical
  replication on Postgres, a separate sync service, or both.

### Monorepo: Bun and Turborepo

- One repository holds everything: the apps, shared packages, infrastructure,
  brand assets and meeting notes.
- Bun is the package manager and script runner. If Bun causes problems, we
  move away from it rather than spend time working around it.
- Turborepo provides task caching. It reads Bun's text lockfile (`bun.lock`)
  and only reruns packages affected by a change.
- Worker code runs on Cloudflare's runtime, not on Bun. Tests for Worker code
  use Vitest with Cloudflare's Workers test pool.

### Phone and SMS

- **Incoming calls stay on AirCall.** We integrate with its API for caller
  lookup, call outcomes and source attribution.
- **Technicians' outgoing calls and SMS use Telnyx.**
  1. The technician taps "call" in the app.
  2. Our API calls the technician's phone.
  3. It then connects them to the customer, showing the company number for
     that brand.
  4. The call is logged against the job.

  We build this masking ourselves, which takes little code with either
  provider.
- **Why Telnyx:** it is cheaper per minute than Twilio. More importantly, its
  Number Reputation API reports spam scores per number and helps clear "likely
  scam" labels, which technicians reported as a problem with Workiz calls. It
  also offers branded calling, which shows the business name on the
  customer's screen.
- **Before launch:** register our numbers with the Free Caller Registry.
- **SMS:** A2P 10DLC registration is required for business SMS in the US.

### Email: AWS SES

- We send through SES, not Cloudflare's email sending, which is still young
  and has limits that can be surprising.
- **Two channels:**
  - **Transactional:** confirmations, invoices, estimates, password resets.
    Needed now.
  - **Marketing:** possibly later.
- Each channel gets its own sending subdomain and its own SES configuration
  set, so marketing complaints never hurt invoice delivery.
- Marketing mail needs one-click unsubscribe, which Gmail and Yahoo require
  for bulk senders.
- Workers call SES by signing requests with `aws4fetch`. No AWS SDK is
  needed.
- Incoming mail, such as leads and supplier invoices, is suggested to go
  through Cloudflare Email Routing to a Worker. This is not confirmed.

### Maps

- Cost is not the deciding factor; we want the best option.
- Recommended (not yet confirmed): Google Maps Platform for everything:
  - address search and geocoding;
  - maps;
  - routes and route optimization.
- Google has the best US address data. Its terms also require its place data
  to be shown on Google maps, so using Google for the maps too avoids terms
  problems.
- On mobile, `react-native-maps` can use Google on both iOS and Android.

### PDFs

- Branded estimates, invoices and reports are HTML templates rendered to PDF
  on Cloudflare (Browser Rendering).
- The branding logic lives in one place for the screen, email and PDF.

### AI

- All AI calls go through **Cloudflare AI Gateway**. It gives us logging,
  caching, rate limits, fallbacks and one place to manage providers.
- We choose the **best price and performance model for each task**. That may
  be a model from any vendor, and different tasks may use different models if needed.
- In code, AI calls use `effect/ai` against the gateway's OpenAI-compatible
  endpoint. The model is chosen in configuration, not in code.
- Planned uses include:
  - drafting estimates and scopes;
  - reading lead emails;
  - tagging calls.

### Analytics and errors: PostHog

- PostHog covers product analytics, session replay, feature flags and error
  tracking, on the web, on Workers and on mobile.
- On mobile, PostHog's React Native SDK also captures native iOS and Android
  crashes. This needs:
  - `nativeCrashes: true` in the SDK setup;
  - the `@posthog/react-native-plugin` package;
  - native symbol upload during the build.
- Sentry is added to the mobile app only if PostHog turns out to miss native
  crashes or app freezes (Android ANRs). These are most likely in the payment,
  location and camera modules.

### Payments

- The payment processor is not decided, and the decision will take a while.
  It affects:
  - Tap to Pay;
  - card surcharges;
  - ACH;
  - how Zelle payments are recorded.
- What we know about Tap to Pay:
  - **iPhone:** iPhone XS or newer, on a current iOS. iPads cannot do it.
  - **Android, using Stripe's requirements as a reference:**
    - built-in NFC;
    - Android 13 or newer;
    - a security update from the last 12 months;
    - Google Play services;
    - not rooted, with Developer Options off.

    Most Android tablets do not qualify.
  - It always needs a connection.
  - The fallbacks are a Bluetooth card reader or a payment link sent by SMS.
- Before choosing a processor, collect the exact phone and tablet models the
  technicians use.

## Open questions

- The structure under an organization: parent and franchise relationships,
  brands, regions, and how they are standardized.
- Whether Better Auth's dynamic access control supports multiple roles per
  member and the own/org scope, or whether we keep role tables ourselves.
- Payment processor.
- Maps provider: confirm Google Maps Platform.
- Incoming email: confirm Cloudflare Email Routing.
- The first data model: organization, member, role, customer, property, job,
  visit, estimate and invoice.

## Repository layout

This is a starting point, not a rule. It will change as we build.

```
chimcare-os/
├── apps/
│   ├── api/            # One Worker serving os.chimcare.com:
│   │                   #   /api/*        Effect HTTP API handlers
│   │                   #   /api/docs     API docs (Scalar, open source)
│   │                   #   /api/auth/*   Better Auth
│   │                   #   /mcp          MCP (generated tools bridge)
│   │                   #   /webhooks/*   Telnyx, AirCall, Formspree, payments
│   │                   #   Runmill engine and dashboard; web app static files
│   ├── web/            # Office app: Vite, TanStack Router, TanStack DB, UI libraries
│   └── mobile/         # Technician app: Expo, EAS, TanStack DB with offline writes
├── packages/
│   ├── contract/       # HTTP API definition: endpoints, errors, permissions
│   │                   #   → handlers, openapi.json (checked in), typed client, MCP
│   ├── domain/         # Effect Schemas, tagged IDs, business rules
│   │                   #   (commission, pricing, tax), shared by server and apps
│   ├── permissions/    # The permission list and preset role templates
│   ├── db/             # Drizzle schema, relations, RLS policies, migrations
│   ├── collections/    # TanStack DB collections and mutations for web and mobile
│   ├── services/       # Effect services: Telnyx, AirCall, SES, maps, AI Gateway,
│   │                   #   storage, PDF rendering, Workiz, payments (later)
│   └── jobs/           # Runmill tasks: Workiz sync and import, automations,
│                       #   scheduled alerts
├── infra/              # Alchemy v2: Worker, Hyperdrive, R2, PlanetScale database
│                       #   and branches, DNS, SES
├── docs/               # This document and later decision records
├── brand/              # Logo, app icon, favicon
├── meetings/           # Discovery meeting summaries, transcripts, recordings
├── .repos/             # a similar setup to this: https://github.com/pingdotgg/t3code/tree/main/.repos 
│                           with alchemy and effect for agent to check as needed.
└── turbo.json, package.json (Bun workspaces), shared tsconfig
```

Notes on the layout:
- **No Cloudflare code in the client packages.** `contract`, `domain`,
  `permissions` and `collections` do not depend on Cloudflare, so the web and
  mobile apps can import them without pulling in server code.

## Changing this document

1. Discuss the change and **confirm it with Mendy**.
2. Update this document in the same pull request as the code that follows
   from it.
3. For larger decisions, add a short record under `docs/decisions/` covering
   what was decided, why, and what else was considered.
