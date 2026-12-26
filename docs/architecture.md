# HØEM — Software Architecture

Oct 8, 2026 · @Adri · Version 0.1 (draft)

## 1. Introduction

HØEM is a single Next.js application backed by Supabase (PostgreSQL in the EU), with privacy enforced inside the database by row-level security. This document explains how the system is built and why, so that every requirement in the Software Requirements Specification (SRS) has a clear home in the code.

### 1.1 Standards used

| Standard                   | What it gives this document                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------- |
| ISO/IEC/IEEE 42010:2022    | What an architecture description must contain: stakeholders, concerns, views and the rationale behind decisions |
| C4 model (Simon Brown)     | How the diagrams are drawn: system context, containers, components                                              |
| arc42 (lite)               | The section order: context, building blocks, runtime, deployment, decisions, quality                            |
| ADR, Michael Nygard format | One short record per significant decision: context, decision, consequences                                      |
| RFC 2119                   | MUST, SHOULD and MAY carry the same meaning as in the SRS                                                       |

### 1.2 Quality goals

The five goals below drive every trade-off, in this order of priority.

| Priority | Goal                                                                       | Main SRS requirements                             |
| -------- | -------------------------------------------------------------------------- | ------------------------------------------------- |
| 1        | Privacy: no member ever sees data the household rules hide from them       | NFR-SEC-001, FR-HH-001 to 010, NFR-LEG-001 to 003 |
| 2        | Accessibility: WCAG 2.2 AA in both themes                                  | NFR-A11Y-001 to 006                               |
| 3        | Maintainability by one part-time developer                                 | NFR-MNT-001 to 005                                |
| 4        | Responsiveness: shared changes visible in under 2 s, LCP ≤ 2.5 s on mobile | FR-SHOP-003, NFR-PERF-001 to 003                  |
| 5        | Zero running cost on free tiers                                            | SRS 2.4 constraints                               |

### 1.3 Stakeholders

| Stakeholder                   | Concern                                                                   |
| ----------------------------- | ------------------------------------------------------------------------- |
| Household members (end users) | Their private data stays private; the app is fast and simple              |
| The developer                 | Clear structure, few moving parts, fast feedback from tests               |
| Recruiters and interviewers   | A demo that works in a minute; code and decisions that are easy to follow |

## 2. System context and containers

HØEM is one web app on Vercel and one Supabase project, both in the EU; the browser talks to the app over HTTPS and to Supabase Realtime directly for live list updates.

```mermaid
flowchart LR
  user(["Household member<br/>browser or installed PWA"])
  subgraph vercel["Vercel · fra1"]
    app["Web app<br/>Next.js"]
  end
  subgraph supabase["Supabase · EU"]
    auth["Auth"]
    db[("PostgreSQL<br/>RLS policies")]
    realtime["Realtime"]
    storage["Storage"]
    jobs["Jobs<br/>Edge Functions + pg_cron"]
  end
  resend["Resend<br/>e-mail"]
  push["Push services<br/>Apple, Google, Mozilla"]

  user -- HTTPS --> app
  user -- live list updates --> realtime
  app -- user's JWT --> db
  app --> auth
  app --> storage
  app --> resend
  realtime --> db
  jobs --> db
  jobs --> push
  push --> user
  auth -- SMTP --> resend

  style db stroke-width:3px
```

PostgreSQL, highlighted, is where privacy is decided: the app and the browser reach data only with the user's own token, so the row-level security policies in section 7 apply to every query and every live update.

| Container | Technology                                                        | Responsibility                                                   |
| --------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- |
| Web app   | Next.js (App Router), React, TypeScript, Tailwind, TanStack Query | Pages, Server Actions, REST API, PWA manifest and service worker |
| Database  | PostgreSQL 17 on Supabase, Drizzle ORM                            | All data, RLS policies, triggers, helper functions               |
| Auth      | Supabase Auth                                                     | Sessions, email and Google sign-in, anonymous demo sessions      |
| Realtime  | Supabase Realtime                                                 | Shopping list changes and presence                               |
| Storage   | Supabase Storage                                                  | Recipe photos and avatars in private buckets                     |
| Jobs      | Supabase Edge Functions (Deno) + pg\_cron                         | Reminder dispatch, demo cleanup, invitation expiry               |
| E-mail    | Resend                                                            | Invitation and account e-mails                                   |
| Push      | Browser push services (Apple, Google, Mozilla)                    | Delivering reminders to devices                                  |

## 3. Architecture decisions

Nineteen decisions shape the system. Each lives as its own file in `docs/adr/`, written in Michael Nygard's format, so it can be reviewed in a pull request and superseded later without rewriting history. The index with dates is `docs/adr/README.md`.

| ADR                                                                   | Decision                                                                                | Status   |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | -------- |
| [001](adr/0001-modular-monolith.md)                                   | One Next.js application in one GitHub repository (modular monolith)                     | Accepted |
| [002](adr/0002-supabase-backend.md)                                   | Supabase as the backend platform, hosted in the EU                                      | Accepted |
| [003](adr/0003-drizzle-and-sql-migrations.md)                         | Drizzle ORM for queries and schema; plain SQL migrations for policies                   | Accepted |
| [004](adr/0004-two-layer-authorization.md)                            | Authorization in two layers: application services and PostgreSQL RLS                    | Accepted |
| [005](adr/0005-server-actions-and-rest-api.md)                        | Server Actions for the web app; REST API v1 described with OpenAPI 3.1                  | Accepted |
| [006](adr/0006-visibility-at-write-time.md)                           | Visibility of private records is decided when they are written                          | Accepted |
| [007](adr/0007-money-as-integer-cents.md)                             | Money stored as integer cents, one currency per household                               | Accepted |
| [008](adr/0008-reminders-icalendar-web-push.md)                       | Reminders as iCalendar rules, dispatched by a database scheduler, sent with Web Push    | Accepted |
| [009](adr/0009-delete-with-undo.md)                                   | Deletes are immediate after a 5-second undo window; no soft delete                      | Accepted |
| [010](adr/0010-testing-strategy.md)                                   | Test pyramid: test-first for domain and services, end-to-end per story                  | Accepted |
| [011](adr/0011-demo-with-anonymous-sessions.md)                       | Demo mode with anonymous sessions and per-visitor copies                                | Accepted |
| [012](adr/0012-internationalisation.md)                               | Internationalisation with next-intl; locale from the profile, not the URL               | Accepted |
| [013](adr/0013-production-supabase-in-ireland.md)                     | Production Supabase project stays in Ireland (`eu-west-1`); staging in Frankfurt        | Proposed |
| [014](adr/0014-migration-pipeline.md)                                 | Migrations tested in CI, applied on merge to staging then production; expand/contract   | Proposed |
| [015](adr/0015-locale-through-an-internal-rewrite.md)                 | Locale chosen in the proxy and rewritten to a hidden `[locale]` segment                 | Proposed |
| [016](adr/0016-session-only-in-httponly-cookies.md)                   | Session only in HttpOnly cookies; no Supabase browser client                            | Proposed |
| [017](adr/0017-active-household-in-a-cookie.md)                       | Active household in an HttpOnly cookie, checked against memberships on every request    | Proposed |
| [018](adr/0018-theme-in-a-cookie-with-an-inline-script.md)            | Theme in a readable cookie, applied by an inline script before the first paint          | Proposed |
| [019](adr/0019-delete-account-with-a-security-definer-function.md)    | Delete an account through a security definer function, without the service-role key     | Proposed |
| [020](adr/0020-commit-undoable-deletes-on-pagehide-with-keepalive.md) | A delete waiting for its undo is sent on pagehide with a keepalive request to `/api/v1` | Proposed |
| [021](adr/0021-rate-limits-in-postgres.md)                            | REST API rate limits counted in Postgres by a security definer function                 | Proposed |

## 4. Code organisation and conventions

Code is grouped by feature first and by layer second, so everything about shopping lives in one folder and a reader never hunts across the tree.

### 4.1 Repository layout

Folders marked _(planned)_ come with the milestone that needs them (`docs/roadmap.md`).

```
hoem/
├── src/
│   ├── app/                     Next.js routes only: pages, layouts, route handlers
│   │   ├── [locale]/            hidden locale segment filled in by proxy.ts (ADR-015)
│   │   │   ├── (auth)/          sign-in, sign-up, password reset, e-mail confirmation
│   │   │   ├── (app)/           signed-in area with the app shell: home, meals, shopping,
│   │   │   │                    expenses, planner, notifications, settings
│   │   │   └── (focus)/         signed-in flows without the shell, such as a new household
│   │   └── api/v1/              REST route handlers (thin: parse, call service, respond)
│   ├── features/                one folder per bounded context, each with its own docs/features/ page
│   │   ├── auth/                sign-up, sign-in, sessions, password reset
│   │   ├── account/             change e-mail and password, delete the account
│   │   ├── profile/             name, photo, theme and language
│   │   ├── households/          households, types, members, roles, the active household
│   │   ├── settings/            the settings menu
│   │   ├── shell/               tab bar, sidebar and header
│   │   ├── home/                the Home hub (the dashboard grows here in M6)
│   │   └── meals/, shopping/, expenses/, planner/, notifications/   (planned)
│   ├── design-system/           tokens, contrast checks and components
│   ├── db/
│   │   ├── schema/              Drizzle table definitions
│   │   └── seed/                local test data (the demo template comes in M6)
│   ├── lib/                     Supabase clients, errors, Problem Details, env, i18n, theme
│   └── proxy.ts                 locale rewrite and session refresh (ADR-015, ADR-016)
├── supabase/
│   ├── migrations/              generated + hand-written SQL (policies, triggers), ADR-014
│   ├── tests/database/          pgTAP database and policy tests
│   ├── templates/               Auth e-mail templates
│   └── functions/               Edge Functions: dispatch-reminders, cleanup-demo (planned)
├── messages/                    en.json (es.json comes with FR-I18N-001)
├── tests/e2e/                   Playwright specs, one per user story, and their support/ helpers
├── scripts/                     screenshot tools (pnpm app:capture, pnpm screens:capture)
└── docs/                        see docs/README.md
```

### 4.2 Layers inside a feature

Dependencies only point down. ESLint fails the build when one points up (`eslint-plugin-boundaries` and, for the domain, `no-restricted-imports`, in `eslint.config.mjs`); unit tests are exempt so they can reach the layer they test.

| Layer        | Files                                 | May import                                                   | Responsibility                                           |
| ------------ | ------------------------------------- | ------------------------------------------------------------ | -------------------------------------------------------- |
| Presentation | `components/`, `app/` pages           | Server Actions, schemas, domain; service types only          | Render, collect input, show errors                       |
| Entry points | `actions.ts`, `app/api/v1/…/route.ts` | Service, repository (to hand it to the service), schemas     | Auth session, input parsing, wiring, response mapping    |
| Application  | `service.ts`                          | Domain, schemas; never the repository                        | Use cases, membership and role checks                    |
| Domain       | `domain/*.ts`                         | Other domain files only: no React, Next.js, Supabase or `db` | Pure rules: splits, merging ingredients, next occurrence |
| Data         | `repository.ts`                       | `src/db`, `src/lib`, the service's gateway type and errors   | Queries, always scoped by `household_id`                 |

**Gateways (dependency inversion).** A service does not import its repository. It declares the data access it needs as a type, its gateway (`HouseholdGateway` in `households/service.ts`), and receives one as an argument. `repository.ts` implements that type (`householdGateway`), and the entry point, a Server Action or a route handler, passes it in: `activeHousehold(householdGateway)`. Business rules therefore depend on an interface they own, not on Supabase, and service tests pass a fake gateway instead of a database.

Between features, only `index.ts` may be imported, from anywhere in `src/`. End-to-end specs are the exception: they import a feature's pure `domain/` and `schemas.ts` directly, because `index.ts` also brings `server-only` code.

Shared contracts sit beside them: `schemas.ts` (Zod, used by forms, actions and the API) and `index.ts` (the only file other features may import).

**Schemas (NFR-SEC-002).** Each feature exposes its Zod schemas in `schemas.ts`, and every input is parsed with them on the server, whatever the client did. The same schema runs in the form before submitting, so most mistakes show without a round trip, and again in the Server Action or route handler. Messages are message keys (`Auth.validation.*`), never English text, so the form translates them; `formFieldErrors` (`src/lib/validation.ts`) turns a `ZodError` into one key per field for the form, and `ValidationError.fromZod` turns it into the `errors` list of a 422 Problem Details response for the API; both name a field by its full path (`split.userId`), and a rule about the whole input has no field. Errors never echo the rejected value, which may be personal data.

### 4.3 Naming

| Thing                    | Convention                                   | Example                                      |
| ------------------------ | -------------------------------------------- | -------------------------------------------- |
| Files and folders        | kebab-case                                   | `shopping-item-row.tsx`                      |
| React components, types  | PascalCase                                   | `ShoppingItemRow`, `Expense`                 |
| Functions, variables     | camelCase, verbs for functions               | `splitEqually()`, `amountCents`              |
| Database tables, columns | snake\_case, plural tables                   | `shopping_items.checked_at`                  |
| Constants, env vars      | UPPER\_SNAKE\_CASE                           | `VAPID_PUBLIC_KEY`                           |
| Branches                 | `type/req-id-short-name`                     | `feat/FR-SHOP-003-realtime-list`             |
| Commits                  | Conventional Commits with the requirement ID | `feat(shopping): live updates (FR-SHOP-003)` |

### 4.4 Errors

Services throw typed `AppError` subclasses, never strings. Each carries a stable code that maps to an HTTP status, a message key in the translation files and, in the API, a Problem Details body (section 5.3).

| Error                   | Code                | HTTP                                                                                                   |
| ----------------------- | ------------------- | ------------------------------------------------------------------------------------------------------ |
| `ValidationError`       | `validation_failed` | 422                                                                                                    |
| `NotAuthenticatedError` | `not_authenticated` | 401                                                                                                    |
| `ForbiddenError`        | `forbidden`         | 403                                                                                                    |
| `NotFoundError`         | `not_found`         | 404 (also for rows RLS hides, so their existence is never revealed)                                    |
| `ConflictError`         | `conflict`          | 409                                                                                                    |
| `DemoRestrictedError`   | `demo_restricted`   | 403                                                                                                    |
| `AuthFailedError`       | `auth_failed`       | 401 (sign-up, sign-in or verification refused; the reason never says whether an e-mail has an account) |
| `AuthFailedError`       | `rate_limited`      | 429 (the same error when Supabase Auth rate-limits the request, so clients back off)                   |
| `RateLimitedError`      | `rate_limited`      | 429 with `Retry-After` (over a rate limit of the REST API, §5.5, ADR-021)                              |

Unexpected errors are logged with a request ID and shown to the user as a generic message with that ID (`internal_error`, 500); stack traces never reach the client. An error's own message is for the logs only and is never sent, not even for typed errors.

### 4.5 Other conventions

- **Configuration** follows the Twelve-Factor App: every secret and URL comes from environment variables, validated at start-up with Zod in `src/lib/env.ts` (public values, also used in the browser) and `src/lib/server-env.ts` (secrets, guarded by `server-only` so a Client Component cannot import them); the app refuses to start if one is missing.
- **Dates:** timestamps are `timestamptz` in UTC; calendar days (a meal, an expense) are `date`; the user's time zone is applied only when displaying.
- **Strings:** no literal user-facing text in components; ESLint (`i18next/no-literal-string`) enforces it on JSX text and on `alt`, `aria-description`, `aria-label`, `label`, `placeholder` and `title`. Messages are typed from `messages/en.json`, so a missing key is a type error.
- **Formatting values:** `formatMoney`, `formatDay` and `formatInstant` in `src/lib/i18n/format.ts`; money is formatted from integer cents without ever becoming a float.
- **Formatting and style:** Prettier and ESLint run on every commit through Husky and lint-staged; TypeScript runs in `strict` mode.
- **Branching:** GitHub Flow. `main` is always deployable; each issue gets a branch and a pull request that must pass CI before merging.

## 5. API design

The web app talks to the server through Server Actions; everything else uses the REST API under `/api/v1`, and both call the same services (ADR-005).

### 5.1 REST conventions

- **Style:** resource-oriented, JSON bodies, nouns in plural, nested under the household they belong to: `/api/v1/households/{householdId}/expenses`.
- **Methods:** `GET` reads, `POST` creates (201 + `Location` header), `PATCH` updates partially, `DELETE` removes (204). Actions that are not CRUD use a verb sub-resource: `POST /shopping-lists/{id}/finish`.
- **Identifiers:** UUID v7 (time-ordered, so indexes stay compact); never sequential numbers that reveal how many records exist.
- **Formats:** dates ISO 8601 (`2026-10-08`, `2026-10-08T09:00:00Z`), money as `{"amountCents": 8640, "currency": "EUR"}`, property names in camelCase.
- **Pagination:** cursor-based, `?limit=50&cursor=…`, with `nextCursor` in the response; stable under inserts, unlike page numbers.
- **Versioning:** a breaking change creates `/api/v2`; additive fields do not.

### 5.2 Authentication

Requests send the Supabase access token as `Authorization: Bearer <jwt>`. The route handler creates a Supabase client with that token (`createTokenClient`), so every query runs as the user and RLS applies (ADR-004). A request without that header uses the session cookie, accepted only when its `Origin` is the app's own, which guards against cross-site request forgery; `apiCredentials` (`src/lib/api-credentials.ts`) decides, and a malformed header is refused. Every write route then calls `limitWrites` (`src/lib/rate-limit.ts`) before the service, so a client over 60 write requests per minute gets 429 Problem Details with `Retry-After` (§5.5, ADR-021); the single keepalive request the web app sends on unload stays far below it. The web app calls the API only to send a delete when the page unloads (ADR-020). The web app uses the same token through HTTP-only cookies managed by `@supabase/ssr` (ADR-016): `src/proxy.ts` refreshes the session on every page request, sends signed-out visitors to `/sign-in?next=…` (only `/sign-in`, `/sign-up` and `/auth/*` are public) and applies the no-cache headers that `@supabase/ssr` asks for, so a CDN never stores a response that sets auth cookies. Sign-up sends a verification e-mail whose link goes to `/auth/confirm`, which verifies the one-time token and starts the session; passwords go only to Supabase Auth (NFR-SEC-003), with at least 10 characters and at most 72 bytes.

### 5.3 Errors

Every error response follows RFC 9457 (Problem Details for HTTP APIs), with content type `application/problem+json`, built by `problemResponse` in `src/lib/problem-details.ts` from the `AppError` a service throws:

```json
{
  "type": "https://hoemapp.com/problems/validation_failed",
  "title": "The request has invalid fields",
  "status": 422,
  "instance": "/api/v1/households/0192…/expenses",
  "requestId": "req_8f3a…",
  "errors": [{ "field": "amountCents", "code": "too_small" }]
}
```

### 5.4 Documentation

The OpenAPI 3.1 document is generated at build time from the Zod schemas (`@asteasolutions/zod-to-openapi`), served at `/api/v1/openapi.json` and rendered at `/api/docs`. A CI step fails if a route has no schema, so the documentation cannot drift from the code.

### 5.5 MVP resources

| Resource      | Endpoints                                                                                                                                     | Requirements                          |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Households    | `GET/POST /households`, `GET/PATCH/DELETE /households/{id}`                                                                                   | FR-ACC-004, FR-ACC-009, FR-HH-001     |
| Profile       | `DELETE /profile/avatar` (204; the web app sends it with keepalive on unload, ADR-020)                                                        | FR-ACC-007                            |
| Members       | `GET /households/{id}/members`, `PATCH/DELETE …/members/{userId}`                                                                             | FR-ACC-006, FR-HH-006                 |
| Invitations   | `POST /households/{id}/invitations`, `POST /invitations/{token}/accept`                                                                       | FR-ACC-005                            |
| Recipes       | `GET/POST /households/{id}/recipes`, `GET/PATCH/DELETE …/recipes/{recipeId}`                                                                  | FR-MEAL-001, FR-MEAL-002              |
| Meal plan     | `GET …/meal-plan?from=&to=`, `PUT …/meal-plan/{date}/{slot}`                                                                                  | FR-MEAL-003 to 006                    |
| Shopping      | `GET/POST …/shopping-lists`, `POST …/shopping-lists/{listId}/items`, `PATCH/DELETE …/items/{itemId}`, `POST …/shopping-lists/{listId}/finish` | FR-SHOP-001 to 004, FR-INT-001 to 003 |
| Expenses      | `GET/POST …/expenses`, `PATCH/DELETE …/expenses/{expenseId}`, `GET …/balances`                                                                | FR-EXP-001 to 008                     |
| Budgets       | `GET/PUT …/budgets/{month}`                                                                                                                   | FR-EXP-003, FR-EXP-008                |
| Notes         | `GET/POST …/notes`, `PATCH/DELETE …/notes/{noteId}`, `POST …/notes/{noteId}/reminder/done`                                                    | FR-NOTE-001 to 006                    |
| Notifications | `GET /notifications`, `POST /notifications/read`, `POST/DELETE /push-subscriptions`                                                           | FR-NOTIF-001 to 003                   |

Rate limits: 60 write requests per minute per user and 10 demo sessions per hour per IP address, returning 429 with a `Retry-After` header. The counters live in Postgres, in `private.api_rate_limits`, counted by `public.consume_rate_limit` with the user's own JWT in a fixed window shared by every serverless instance (ADR-021).

## 6. Physical data model

Eighteen tables in the `public` schema hold the MVP. Every row of household content reaches a `household_id`, either in its own column or through its parent (an ingredient through its recipe), and that column is what row-level security checks; only profiles, push subscriptions and notifications belong to a user instead.

```mermaid
erDiagram
  profiles ||--o{ memberships : "belongs to"
  households ||--o{ memberships : has
  households ||--o{ invitations : sends
  households ||--o{ recipes : owns
  recipes ||--o{ recipe_ingredients : lists
  households ||--o{ meal_plan_entries : plans
  recipes |o--o{ meal_plan_entries : "cooked in"
  households ||--o{ shopping_lists : keeps
  shopping_lists ||--o{ shopping_items : holds
  households ||--o{ expenses : records
  expenses ||--|{ expense_shares : "split into"
  households ||--o{ budgets : sets
  households ||--o{ notes : writes
  notes ||--o| reminders : schedules
  reminders ||--o{ reminder_recipients : notifies
  profiles ||--o{ notifications : receives
  profiles ||--o{ push_subscriptions : registers
  households ||--o{ activity_events : logs
```

Households, highlighted, own every module's tables; memberships join users to households and carry the role used by every policy.

### 6.1 Common rules

- Primary keys are `uuid` v7 (`id uuid primary key default uuid_generate_v7()`), except link tables, which use composite keys.
- Every table has `created_at timestamptz not null default now()`; editable ones add `updated_at`, maintained by a trigger.
- Foreign keys to a household use `on delete cascade`, so deleting a household deletes its data (SRS 6).
- Money is `bigint` cents with `check (amount_cents > 0)`; quantities are `numeric(10,3)`.
- Every `household_id` and every foreign key is indexed; list queries get composite indexes in the order they filter and sort.

### 6.2 Enumerated types

| Type                | Values                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `household_type`    | `single`, `family`, `shared_flat`, `other`                                                                         |
| `member_role`       | `owner`, `member`                                                                                                  |
| `family_role`       | `parent`, `child`, `relative`                                                                                      |
| `visibility`        | `shared`, `private`                                                                                                |
| `meal_slot`         | `breakfast`, `morning_snack`, `lunch`, `afternoon_snack`, `dinner`                                                 |
| `unit`              | `g`, `kg`, `ml`, `l`, `unit`, `tsp`, `tbsp`, `cup`, `pack`                                                         |
| `shopping_category` | `produce`, `dairy`, `meat_fish`, `bakery`, `pantry`, `frozen`, `drinks`, `home_cleaning`, `personal_care`, `other` |
| `expense_category`  | `groceries`, `home`, `utilities`, `eating_out`, `transport`, `leisure`, `health`, `education`, `other`             |

### 6.3 Tables

**Accounts and households**

| Table         | Columns (beyond id and timestamps)                                                                           | Constraints and indexes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `profiles`    | `id` = `auth.users.id`, `display_name`, `avatar_path`, `locale`, `time_zone`, `theme`, `is_minor bool`       | Created by `handle_new_user` on sign-up (name from the sign-up form or, for Google, its `full_name` or `name` unless it contains `@`; missing name → "User", unknown locale → `en`, unknown time zone → `UTC`), together with the user's personal `single` household, named "<name>'s home" in the user's language, which the user owns (FR-ACC-003); `locale` must be supported and `time_zone` one `Intl` can format, also on update; only the owner reads and updates it, never `is_minor`; `avatar_path` must stay in the user's own folder of the `avatars` bucket; deleted with the account                  |
| `households`  | `name`, `type household_type`, `currency char(3)`, `settings jsonb`, `created_by`                            | `settings` holds the type's rules, validated by `householdSettingsSchema`: `roles`, `privateShoppingLists`, `splitting`, `mealPlan`, `privateExpenses` and `mealSlots`, written in full by the database when the household is created, from `private.default_household_settings(type)`, an SQL copy of `defaultSettings(type)` that an E2E test compares with the domain for every type (FR-HH-001); the client never sends them. `settingsMisfits` limits each type to its own rules, and a type change gives the household the rules of its new type and keeps its meal slots, as `settingsAfterTypeChange` does |
| `memberships` | `household_id`, `user_id`, `role member_role`, `family_role family_role null`, `can_join_splits bool`        | PK (`household_id`, `user_id`); `family_role` required only when the household is `family` (trigger)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `invitations` | `household_id`, `email citext`, `family_role`, `token_hash bytea`, `expires_at`, `accepted_at`, `invited_by` | Token stored only as a SHA-256 hash; `expires_at` = sent + 7 days; one pending invitation per household and e-mail; invitees join as members (owners hand over ownership later)                                                                                                                                                                                                                                                                                                                                                                                                                                    |

**Meals and shopping**

| Table                | Columns                                                                                                        | Constraints and indexes                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `recipes`            | `household_id`, `created_by`, `name`, `photo_path`, `servings`, `prep_minutes`, `tags text[]`, `steps text[]`  | GIN index on `tags`; trigram index on `name` for search                                                       |
| `recipe_ingredients` | `recipe_id`, `position`, `name`, `quantity`, `unit`                                                            | Unique (`recipe_id`, `position`)                                                                              |
| `meal_plan_entries`  | `household_id`, `owner_id null`, `visibility`, `date`, `slot meal_slot`, `recipe_id null`, `title`, `servings` | Unique (`household_id`, `owner_id`, `date`, `slot`) with `nulls not distinct`; index (`household_id`, `date`) |
| `shopping_lists`     | `household_id`, `owner_id null`, `visibility`, `name`                                                          | `owner_id` set only when private                                                                              |
| `shopping_items`     | `list_id`, `household_id`, `name`, `quantity`, `unit`, `category`, `added_by`, `checked_at`, `checked_by`      | Index (`list_id`, `checked_at`); `household_id` copied from the list so RLS needs no join                     |

**Money**

| Table            | Columns                                                                                                                                             | Constraints and indexes                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `expenses`       | `household_id`, `created_by`, `paid_by`, `visibility`, `visible_to_parents bool`, `amount_cents bigint`, `category`, `description`, `spent_on date` | Index (`household_id`, `spent_on desc`); `visible_to_parents` set by trigger (ADR-006)                              |
| `expense_shares` | `expense_id`, `user_id`, `amount_cents`                                                                                                             | PK (`expense_id`, `user_id`); deferred check that shares add up to the expense                                      |
| `budgets`        | `household_id`, `owner_id null`, `month date`, `category null`, `limit_cents`                                                                       | Unique (`household_id`, `owner_id`, `month`, `category`) with `nulls not distinct`; `owner_id` null = shared budget |

**Planner and notifications**

| Table                 | Columns                                                                                                              | Constraints and indexes                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `notes`               | `household_id`, `created_by`, `visibility`, `body`, `pinned bool`                                                    | `check (char_length(body) <= 500)`                               |
| `reminders`           | `note_id`, `starts_at timestamptz`, `time_zone`, `rrule text null`, `next_fire_at timestamptz null`, `last_fired_at` | Unique `note_id`; partial index on `next_fire_at` where not null |
| `reminder_recipients` | `reminder_id`, `user_id`                                                                                             | PK (`reminder_id`, `user_id`)                                    |
| `notifications`       | `user_id`, `household_id null`, `kind`, `title`, `body`, `link`, `read_at`                                           | Index (`user_id`, `created_at desc`)                             |
| `push_subscriptions`  | `user_id`, `endpoint text unique`, `p256dh`, `auth`, `user_agent`                                                    | Removed when the push service answers 404 or 410                 |
| `activity_events`     | `household_id`, `actor_id`, `kind`, `entity`, `entity_id`                                                            | Written only for shared records (FR-DASH-005)                    |

## 7. Authorization and row-level security

Every table has RLS enabled with no default access; a row is visible only when a policy says so, and the policies encode the household rules of SRS 3.7 directly.

### 7.1 Helper functions

Policies call a few `security definer` functions so membership is looked up once, by primary key, instead of repeated subqueries. They are `stable`, have a fixed `search_path` and live in the `private` schema: signed-in users must be able to execute them for the policies to work, and the Data API exposes only `public` and `graphql_public`, so they are not callable through `/rpc`.

| Function                                 | Returns true when the current user (`auth.uid()`) …                                               |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `is_member(hh uuid)`                     | belongs to household `hh`                                                                         |
| `is_owner(hh uuid)`                      | is an owner of `hh`                                                                               |
| `is_parent(hh uuid)`                     | has the family role `parent` in `hh`                                                              |
| `can_manage_members(hh uuid)`            | may invite and change members: in a family household a parent (FR-HH-006), in the others an owner |
| `shares_household_with(other_user text)` | shares a household with that user, named by the text id that is an avatar's folder                |

### 7.2 Who can see what

| Record                  | Shared                                      | Private: author       | Private: parent in a family                        | Private: anyone else |
| ----------------------- | ------------------------------------------- | --------------------- | -------------------------------------------------- | -------------------- |
| Expense                 | every member                                | yes                   | yes, when `visible_to_parents` (a child's expense) | no                   |
| Shopping list and items | every member                                | yes                   | no                                                 | no                   |
| Meal plan entry         | every member                                | yes                   | no (families have one shared plan)                 | no                   |
| Note and its reminder   | every member                                | yes                   | no                                                 | no                   |
| Budget                  | every member                                | yes (personal budget) | no                                                 | no                   |
| Recipe                  | every member (recipes have no private mode) | —                     | —                                                  | —                    |

`visible_to_parents` is decided at write time from the household's settings (ADR-006, `privateExpenseVisibleToParents`), so the table above holds for every type. `other` households have no family roles, so their private records stay with their creator.

### 7.3 The expense policies

```sql
alter table expenses enable row level security;

create policy expenses_select on expenses for select using (
  is_member(household_id) and (
    visibility = 'shared'
    or created_by = auth.uid()
    or (visible_to_parents and is_parent(household_id))
  )
);

create policy expenses_insert on expenses for insert with check (
  is_member(household_id)
  and created_by = auth.uid()
  and (visibility = 'shared' or paid_by = auth.uid())
);

create policy expenses_update on expenses for update using (
  created_by = auth.uid()
  or (visibility = 'shared' and is_owner(household_id))
) with check (created_by = auth.uid() or is_owner(household_id));

create policy expenses_delete on expenses for delete using (
  created_by = auth.uid()
  or (visibility = 'shared' and is_owner(household_id))
);
```

The trigger that fills `visible_to_parents` runs `before insert`, ignores any value the client sends, and leaves the column unchanged on update, so nobody can make a past expense more visible.

### 7.4 Other rules enforced in the database

- **Households and memberships:** members read their households and member lists; owners rename and delete a household; only `can_manage_members` can change members, and only an owner can change or remove an owner or make someone an owner; anyone can leave, but the last owner cannot leave, be removed or be demoted (trigger, which locks the household so two owners leaving at once cannot both succeed); deleting an account deletes the households it was the only member of, such as its personal household, while the account of the last owner of a household with other members cannot be deleted until someone else is an owner (`last_owner`). In the same way a family always keeps a parent: the last parent cannot stop being one, leave, be removed or delete their account while the family has other members (`last_parent`, FR-HH-006). Members read each other's name and photo only through `household_members(household_id)`, which returns the role, family role, `display_name` and `avatar_path` of every member in joining order and nothing else from the profiles, which stay readable only by their owner (FR-ACC-006); a member without a profile is still listed, without a name. Owners make someone an owner or step down through `set_member_role(household_id, member_id, new_role)` in every household type, parent or not, so an owner who is a relative is never stuck as the last owner; it changes the role only, never the family role, and refuses non-owners (`not_owner`) and people outside the household (`not_member`). Users delete their own account through `delete_own_account(confirmation)`, which needs their e-mail, refuses while files remain in their avatar folder and can only delete the caller (FR-ACC-007, ADR-019); `family_role` is required in family households and refused in the others (trigger). Nobody inserts households or memberships directly: creating a household and joining one go through `security definer` functions that write everything in one step. `create_household(name, household_type)` makes the caller its owner, and a parent when it is a family; people under 14 cannot create one (NFR-LEG-001). The household type changes only through `change_household_type(household_id, new_type, family_roles)`, which only an owner can call: it locks the household, refuses "single" while others belong and leaving "family" while someone is under 14, needs a family role for every member and at least one parent to become a family (an owner need not be a parent), clears the roles when leaving it and touches no other record, so existing private data keeps its visibility (FR-ACC-009, FR-HH-007; a deferred constraint trigger also refuses a type that does not match the roles). Both are `security invoker` wrappers in `public`, the only part the Data API exposes, around `security definer` functions in `private`. Each refusal carries a stable code in its `HINT` (`minor_creator`, `other_members`, `minor_member`…), which the app matches instead of the message. `settings` changes only through the flows that decide who may change split rules and privacy options (FR-HH-009, FR-HH-010).
- **Invitations:** only `can_manage_members` reads and cancels them, so a child, a relative or a plain member never sees the invitees' e-mails (FR-HH-006); no column grant covers `token_hash`, the key accepting will look them up by. Nobody inserts or updates them directly: `create_invitation(household_id, email, family_role, token_hash)` invites, or renews a pending invitation to the same address with a new token and seven more days, so the earlier link stops working (FR-ACC-005). It receives only the SHA-256 of the token, which the app generates, locks the household against a concurrent type change, and refuses non-managers and people outside the household alike (`not_manager`), a "Just me" household (`single_household`) and a missing or unexpected family role (`family_role_required`, `family_role_not_allowed`). It answers `invited`, `renewed` or `already_member`; the last one, which the acceptance criteria ask for, confirms a member's e-mail, which the member list never shows, so it is a result rather than an error and every call counts against a limit of 60 a minute in its own `invitations` bucket (`rate_limited`, NFR-SEC-006), also when the Data API calls the function directly. A type change keeps pending invitations in line (trigger): leaving a family clears their family roles, becoming a family or "Just me" deletes them. Accepting goes through a `security definer` function that checks the token hash, the expiry and the e-mail of the signed-in user (#28).
- **Minors:** a profile with `is_minor` can join only a `family` household, added by a parent (NFR-LEG-001).
- **Account password:** `own_account_has_password()` tells the caller, and only the caller, whether their account has a password, as a plain yes or no. Supabase Auth gives no sign of it (an account created with Google keeps the same identities after setting one), so a `security definer` function in `private` reads `auth.users`, behind a `security invoker` wrapper in `public`. Without a session, or with the token of a deleted account, it refuses (`not_authenticated`) rather than answering no. The app uses it to ask for the current password before changing it, or to offer "Set a password" (FR-ACC-007, #80).
- **Storage:** recipe photos live under `households/{household_id}/…` in a private bucket; storage policies reuse `is_member`, and the app serves them through short-lived signed URLs. Avatars live in the private `avatars` bucket under `{user_id}/…`, as small WebP files without metadata: their owner uploads them while the account exists and deletes them, and only the owner and people who share a household with them can read them (`shares_household_with`).
- **Realtime:** the browser subscribes to `shopping_items` changes; Supabase checks the `select` policy for each change before sending it, so private items never reach other members.

### 7.5 Testing the policies

Policies are tested with pgTAP (`supabase/tests/database/`, `pnpm db:test`) against a local Supabase, signing in as each person the way PostgREST does after verifying a JWT: `set local role authenticated` and the claims in `request.jwt.claims`. One fixture builds a family (two parents, a child, a relative) and a shared flat (two flatmates). Every row of the table in 7.2 becomes a test that signs in as each person and asserts what they can and cannot read, write and delete. A failing policy test blocks the merge.

## 8. Background jobs, notifications and real time

Three scheduled jobs run inside Supabase (pg\_cron calling Edge Functions with the service-role key); everything a user does still goes through the request path and RLS.

### 8.1 Scheduled jobs

| Job                  | Schedule         | What it does                                                                                                                         | Requirements             |
| -------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------ |
| `dispatch-reminders` | every minute     | Picks reminders with `next_fire_at <= now()` using `for update skip locked`, notifies their recipients, computes the next occurrence | FR-NOTE-003, FR-NOTE-004 |
| `cleanup-demo`       | every hour       | Deletes anonymous users older than 24 h; cascades remove their households                                                            | FR-DEMO-007              |
| `expire-invitations` | daily, 03:00 UTC | Deletes invitations past `expires_at` that were never accepted                                                                       | FR-ACC-005               |

### 8.2 How a reminder reaches a phone

1. A member saves a note with a reminder; the service validates the rule and stores `next_fire_at`, computed in the member's time zone.
2. Every minute, `dispatch-reminders` locks the due rows, so two runs never send the same reminder twice.
3. For each recipient it inserts a row in `notifications` (the in-app centre, FR-NOTIF-003) and sends a Web Push message to each of that user's subscriptions, signed with the VAPID private key.
4. A subscription the push service rejects with 404 or 410 is deleted; other failures are retried on the next run, up to three times.
5. The job stores the next occurrence from the rule, or clears `next_fire_at` for a one-off reminder.
6. On the device, the service worker shows the notification; tapping it opens the note.

### 8.3 Other notifications

| Event                                | Delivered by                          | Recipients                     |
| ------------------------------------ | ------------------------------------- | ------------------------------ |
| Invitation to a household            | E-mail through Resend (transactional) | The invited address            |
| Item added to the shared list        | Push + centre, if the user opted in   | Other members                  |
| Shared budget reaches 80 % and 100 % | Push + centre                         | Owners, or parents in a family |
| Reminder due                         | Push + centre                         | Recipients chosen on the note  |

No notification ever mentions a private record of another member.

### 8.4 Real time

The shopping list subscribes to Postgres changes on `shopping_items` filtered by `list_id`. Each change is checked against RLS before it is sent (section 7.4), arrives in well under the 2-second target of FR-SHOP-003, and is merged into the TanStack Query cache, so the list updates without a reload. Presence ("Marcos is on this list") uses a Realtime presence channel per list.

## 9. Environments, delivery and traceability

Every pull request gets its own preview deployment and must pass the same checks that guard production.

### 9.1 Environments

| Environment                | Address                                       | Web app                    | Database                                         | Data                                       |
| -------------------------- | --------------------------------------------- | -------------------------- | ------------------------------------------------ | ------------------------------------------ |
| Local                      | `localhost:3000`                              | `pnpm dev`                 | Supabase CLI in Docker                           | Seed script: two households, demo template |
| Preview (per pull request) | `*.vercel.app` preview URL                    | Vercel preview             | Supabase staging project, migrations from `main` | Seed data, reset weekly                    |
| Production                 | `https://hoemapp.com` (`www` redirects to it) | Vercel, `fra1` (Frankfurt) | Supabase production project, Ireland (ADR-013)   | Real users and the demo template           |

**Domain and e-mail.** `hoemapp.com` is registered at Cloudflare and served by Vercel; Resend (eu-west-1) sends from `no-reply@hoemapp.com`, also as the SMTP server of Supabase Auth. The records and settings are in `docs/guides/deployment.md`.

### 9.2 Pipeline

GitHub Actions runs these jobs on every pull request; all must pass before merging into `main`. Today rows 1–2 are the `checks` job, 3 is `database`, and 4–5 are `e2e`, one job per browser running in parallel (`e2e (chromium)`, `e2e (chrome)`, `e2e (firefox)`, `e2e (edge)`, `e2e (safari)`), each with its own production build and local Supabase; the OpenAPI check, Lighthouse and the secret and dependency scans are added with the features that need them.

| Order | Job                                         | Fails when                                                                                                                                                                  |
| ----- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Install, type-check, lint, format check     | Any TypeScript, ESLint or Prettier error, including layer and i18n rules                                                                                                    |
| 2     | Unit tests (Vitest) with coverage           | A test fails, or domain and services drop below 80 %                                                                                                                        |
| 3     | Migrations and database tests in Docker     | A migration fails from scratch, a pgTAP or policy test fails (7.2), or the Drizzle schema changed without a migration                                                       |
| 4     | Build and OpenAPI generation                | The build fails (in the `e2e` job) or a route has no schema                                                                                                                 |
| 5     | End-to-end tests (Playwright) with axe-core | A story test fails, an accessibility violation is found in either theme, or a page scrolls horizontally at 360, 768 or 1440 px (Chromium, Chrome, Firefox, Edge and Safari) |
| 6     | Lighthouse CI on the preview URL            | Any score below 90 (NFR-PERF-002)                                                                                                                                           |
| 7     | Secret scanning and dependency audit        | A secret is committed or a high-severity vulnerability is found                                                                                                             |

Merging into `main` applies pending migrations to staging and then to production (production is skipped if staging fails), while Vercel deploys the build. Every migration is backward compatible and merges before the code that uses it (expand/contract, ADR-014), so either can finish first. Releases are tagged with Semantic Versioning (`v1.0.0` at Gate B).

A scheduled workflow (`keep-alive.yml`, every day and on demand) calls the `ping()` SQL function on the staging and production projects with the publishable key, so the free Supabase tier is less likely to pause them (only a paid plan rules it out); it fails loudly if either project does not answer.

### 9.3 Observability

None of this is installed yet; it is planned before the release (`docs/roadmap.md`). Until then, errors reach the Vercel function logs with their request ID.

- Errors from the browser and server will go to Sentry, with the request ID and no personal data in the payload.
- Logs will be structured JSON (`pino`), one line per request, with user and household IDs but never note text or amounts.
- Vercel Analytics will record Core Web Vitals from real visits.

### 9.4 Traceability

Every requirement ID in the SRS appears in the branch name, the commit messages and at least one test name (`it('FR-EXP-007 hides a private expense from other flatmates')`), so a search for an ID finds where it is built and proved.

| Area                                      | Where it is built                           | How it is proved                                  |
| ----------------------------------------- | ------------------------------------------- | ------------------------------------------------- |
| Household rules (FR-HH)                   | Trigger and policies, `features/households` | Policy tests (7.5), E2E per type                  |
| Shopping and real time (FR-SHOP, FR-INT)  | `features/shopping`, Realtime channel       | Unit tests for merging, E2E with two browsers     |
| Expenses and splits (FR-EXP)              | `features/expenses/domain`                  | TDD on splits and balances                        |
| Planner and reminders (FR-NOTE, FR-NOTIF) | `features/planner`, `dispatch-reminders`    | Unit tests for next occurrence across DST changes |
| Demo (FR-DEMO)                            | Clone function, `cleanup-demo`              | E2E: two visitors never see each other's changes  |
| Accessibility (NFR-A11Y)                  | Design system                               | axe-core in E2E, contrast pairs in unit tests     |

### 9.5 Resolved questions

- Domain: `hoemapp.com`, already registered.
- E-mail provider: Resend, account already created; the free tier (3,000 e-mails a month) covers the MVP.
