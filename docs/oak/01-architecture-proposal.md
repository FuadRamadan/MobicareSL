# OAK — Architecture Proposal (Stages 1–5)

**Track. Analyze. Grow.**

| | |
|---|---|
| Status | **Draft for owner approval.** No application code has been written. |
| Date | 2026-12-03 |
| Scope | Stages 1–5 of the master development prompt: discovery, architecture, data model, UI/UX structure, roadmap |
| Decision log | Section 15 lists the decisions the owner needs to make before Phase 1 starts |

---

## Contents

1. [Understanding of OAK](#1-understanding-of-oak)
2. [Recommended technology stack](#2-recommended-technology-stack)
3. [GoDaddy hosting compatibility assessment](#3-godaddy-hosting-compatibility-assessment)
4. [Deployment architecture](#4-deployment-architecture)
5. [PostgreSQL architecture](#5-postgresql-architecture)
6. [Database schema and relationships](#6-database-schema-and-relationships)
7. [Financial ledger design](#7-financial-ledger-design)
8. [AI integration architecture](#8-ai-integration-architecture)
9. [Security architecture](#9-security-architecture)
10. [UI/UX page structure](#10-uiux-page-structure)
11. [Development roadmap](#11-development-roadmap)
12. [Testing strategy](#12-testing-strategy)
13. [Technical risks](#13-technical-risks)
14. [Estimated operating costs](#14-estimated-operating-costs)
15. [Decisions needed from the owner](#15-decisions-needed-from-the-owner)

---

## 1. Understanding of OAK

OAK is a **ledger-backed financial record system with an AI layer on top**, not an AI app that happens to store numbers. That distinction drives every decision below.

**What it does**

- Records money movements for four views: **Personal**, **MediTrace Limited** (company), and **PrimeMetrics** and **MobiCare** (business units inside MediTrace), plus a **Consolidated** view.
- Lets the owner enter activity in plain language ("I spent Le 250 on fuel today"). AI turns it into a *proposed* transaction. The owner approves, and only then is it posted.
- Answers questions ("How much did MobiCare spend this month?") by having the AI call **read-only, permission-checked backend functions**. It never runs free-form database queries.
- Imports bank and mobile-money statements (PDF, CSV, Excel, images) into a review queue. Nothing uncertain is posted automatically.
- Tracks budgets, recurring items, and reconciliations, and sends reminders and summaries.

**The core principles I'll build around**

1. **The ledger is the source of truth.** Balances, reports, budgets, dashboards and AI answers all derive from the same posted journal lines, using the same backend calculation code.
2. **AI proposes; humans approve; code validates.** AI output is never stored as a financial record without schema validation, ID resolution against real records, and explicit approval.
3. **Posted records are immutable.** Corrections happen through reversals and new entries, so the history is always auditable.
4. **Entity separation is enforced on the server**, not by hiding things in the UI.
5. **Portability.** Nothing in the code should depend on GoDaddy specifically, so hosting can change without a rewrite.

**What V1 is not** (per the brief): no asset register, liability/debt management, or net-worth module. The ledger will still contain the internal accounts needed for correctness (for example, intercompany balances and owner capital), but they are hidden from everyday screens.

---

## 2. Recommended technology stack

| Layer | Choice | Why |
|---|---|---|
| Language | **TypeScript** everywhere | One language for frontend, backend, validation schemas and tests. Type-safe API contracts shared by both sides. |
| Frontend | **React + Vite** single-page app, React Router, TanStack Query | Builds to static files that any host can serve. Light on the server, which matters on shared hosting. |
| UI kit | **Tailwind CSS** + accessible headless components (Radix / shadcn-style), **Apache ECharts** for charts | Fast to build a premium dark/light design system. ECharts handles financial charts well on mobile. |
| PWA | `vite-plugin-pwa` (service worker, install prompt, offline read cache) | Installable on phones, and cached screens load instantly on slow networks. |
| Backend | **Hono** on Node.js | Small, fast, built on web standards. The same code runs on Node (GoDaddy), Cloudflare Workers, Vercel, Fly.io or a VPS. **This is the main portability hedge.** |
| Validation | **Zod** | One schema validates API input, AI output, and generates the OpenAPI docs. |
| Database access | **Drizzle ORM** + `drizzle-kit` migrations | SQL-first, type-safe, versioned migrations. Works with Neon's drivers. |
| DB driver | `@neondatabase/serverless` (WebSocket/HTTP over port 443), with standard `pg` as an alternative | Works even if the host blocks outbound port 5432 (see §3). |
| Money maths | Integer **minor units (BigInt)** + `decimal.js` for FX rates | No floating-point numbers anywhere in financial calculations. |
| AI | **Claude API** via the official `@anthropic-ai/sdk`, using structured outputs and tool use | Schema-constrained outputs fit the "validated transaction object" requirement exactly. |
| File parsing | `papaparse` (CSV), `exceljs` (Excel), Claude document/vision input (PDF, images) | No OCR engine or headless browser needed on the server, which a shared host couldn't run anyway. |
| PDF reports | `pdfmake` (pure JavaScript) | Headless-Chrome PDF generation won't run on shared hosting. |
| Auth | Own implementation: `crypto.scrypt` password hashing, TOTP 2FA (`otplib`), server-side sessions in Postgres | No native modules (these often fail to compile on shared hosts) and no paid auth service. |
| Testing | **Vitest** (unit and integration against real Postgres), **Playwright** (end-to-end, mobile viewports) | Financial-integrity tests run against a real PostgreSQL database, not mocks. |
| CI/CD | **GitHub Actions** | Typecheck, test, build, migrate, deploy. Free for this volume. |
| Repository layout | pnpm monorepo: `apps/web`, `apps/api`, `packages/core` (ledger, money, FX: pure and heavily tested), `packages/db`, `packages/ai`, `packages/contracts` | Enforces the required separation of presentation, business logic, data, and AI layers. |

**Alternatives I considered and rejected**

- **Next.js:** Excellent framework, but on shared hosting it uses more memory, its build is heavy, and it nudges you toward Vercel-specific features. A static SPA plus a small API is lighter and more portable. *Trade-off:* no server-side rendering, which a logged-in finance app doesn't need.
- **PHP/Laravel:** The most natively compatible option for cPanel hosting, and a credible **fallback** if the Node.js proof of concept fails. I don't recommend it as first choice: it's a second language, the AI SDK ecosystem is weaker, and type sharing between frontend and backend is lost.
- **Hosted auth (Clerk, Auth0):** Adds recurring cost and a third party that holds identity for a financial system. A careful in-house implementation is manageable for this scale.

---

## 3. GoDaddy hosting compatibility assessment

### What I could verify (public documentation)

- GoDaddy's cPanel Web Hosting now offers **"Setup Node.js App"** (CloudLinux/Phusion Passenger), with current LTS versions. GoDaddy's help pages mention both Node.js 22 and Node.js 24.
- GoDaddy also sells a **Node.js Hosting** deploy flow that uses a slot in a cPanel Web Hosting plan. Apps must have a top-level `package.json`, a start script, and must read the port from `process.env.PORT`.
- cPanel provides **cron jobs**, **SSH access** (on Deluxe and above), **AutoSSL** certificates, and email.

### What I could not verify, and why it matters

| Unknown | Why it matters for OAK | Mitigation built into the design |
|---|---|---|
| Whether **outbound port 5432** to Neon is open | Standard PostgreSQL connections use 5432. Shared hosts often block it. | Use Neon's **serverless driver over 443 (HTTPS/WebSocket)**, which looks like normal web traffic. |
| **Memory and process limits** (CloudLinux LVE) on Deluxe | Node apps get killed if they exceed limits. Imports and report generation are the heaviest operations. | Keep the server lean. Send PDF/image parsing to Claude. Stream large exports. No headless browser. |
| **Passenger idle shutdown** | Passenger stops idle apps, so the first request after a quiet period is slow (a cold start of a few seconds). In-process timers and schedulers die with the process. | **No in-process schedulers.** All scheduled work (recurring items, reminders, summaries, email queue) runs from **cPanel cron** calling a CLI script. Cold starts are softened by PWA caching. |
| **Request timeout** at the Apache/Passenger proxy | AI assistant answers can take 10–60 seconds. Statement extraction can take longer. | Stream assistant answers (server-sent events). Run statement extraction as a **background job record** processed by cron or a short polling worker, with the UI polling for status. |
| **Proxy buffering** of streamed responses | Buffering would break streaming. | Fall back to polling if the PoC shows buffering. |
| **Upload size limits** and disk space | Receipts and statements | Validate size on the client and server. Store files outside `public_html` behind a storage interface (S3/R2 later without code changes). |
| **Outbound HTTPS** to `api.anthropic.com` | Required for all AI features | Tested in the PoC. |

### Verdict

GoDaddy Deluxe is **probably workable for a single-owner V1**, provided the design avoids long-running processes and port 5432. It **cannot be confirmed without a proof of concept on the actual account**. Shared hosting is the riskiest part of the agreed infrastructure. Everything else (Neon, Claude, GitHub, Namecheap) is a solid fit.

### Proposed proof of concept (before Phase 1)

**Purpose:** a disposable app, about one hour of work, that measures the real environment so we don't build on assumptions. It's not part of the product.

It will report:

1. Node.js version and whether `Setup Node.js App` is available on this exact plan
2. Memory limit and the number of concurrent processes
3. Whether a Neon connection works over 5432 **and** over 443 (serverless driver), with round-trip latency
4. Whether `api.anthropic.com` is reachable, and whether a 60-second streamed response arrives unbuffered
5. Cold-start time after the idle shutdown
6. Whether a cPanel cron job can run a Node script that writes to Neon
7. Maximum upload size, and writable storage outside `public_html`
8. Whether a `tmp/restart.txt` deploy over SSH/SFTP from GitHub Actions works

**I need the owner's help with this.** I can't reach the GoDaddy account from here. Either the owner runs it with my step-by-step instructions, or provides SFTP/SSH deploy credentials as GitHub Actions secrets (never pasted in chat).

### Fallback if the PoC fails (no rewrite needed thanks to Hono)

| Option | Cost | Notes |
|---|---|---|
| **A. Cloudflare Workers** for the API; GoDaddy serves only the static frontend, or Cloudflare Pages serves everything | Free tier (100k requests/day); paid plan $5/month | Hono runs natively. Neon's serverless driver is designed for this. No cold-start or process-limit problems. **My preferred fallback.** |
| B. Fly.io or Railway small container | About $3–7/month | A normal long-running Node process. |
| C. A small VPS (Hetzner, DigitalOcean) | About $5–6/month | Most control, but you manage server patching yourself. |
| D. Rewrite the API in PHP to suit GoDaddy | Developer time | Not recommended. |

---

## 4. Deployment architecture

```mermaid
flowchart LR
  subgraph Client["Owner's phone / laptop"]
    PWA["OAK PWA<br/>(React SPA + service worker)"]
  end
  subgraph Namecheap["Namecheap DNS"]
    DNS["oak.&lt;domain&gt; → GoDaddy IP<br/>SPF / DKIM / DMARC"]
  end
  subgraph GoDaddy["GoDaddy Deluxe (cPanel)"]
    APP["Node.js app (Passenger)<br/>Hono API + serves SPA files"]
    CRON["cPanel cron<br/>every 5 min / daily"]
    FILES["Private file storage<br/>(outside public_html)"]
    SMTP["cPanel SMTP"]
  end
  subgraph Neon["Neon PostgreSQL"]
    DB[("main branch: production")]
    STG[("staging branch")]
  end
  CLAUDE["Claude API"]
  GH["GitHub Actions<br/>test → build → migrate → deploy<br/>nightly encrypted backup"]

  PWA -- HTTPS --> DNS --> APP
  APP -- "443 (serverless driver)" --> DB
  APP -- HTTPS --> CLAUDE
  APP --> FILES
  CRON --> APP
  APP --> SMTP
  GH -- "SSH/SFTP deploy" --> APP
  GH -- migrations --> DB
  GH -- "pg_dump" --> DB
```

**Key points**

- **One deployable app on one domain.** The API serves the built SPA, so cookies are first-party and there's no CORS to configure.
- **Build in CI, not on the host.** GitHub Actions bundles the server into a single JavaScript file with production dependencies, then uploads it over SSH/SFTP and touches `tmp/restart.txt`. The shared host never compiles anything.
- **Migrations run from CI** against Neon, in order: staging branch first, then production.
- **Secrets** live in GitHub Actions secrets and the cPanel Node.js app's environment variables. Never in the repository or the frontend bundle.
- **Neon branching:** a `staging` branch copies production instantly for testing migrations, and test runs use throwaway branches.
- **Backups:** Neon's built-in point-in-time restore window is short on lower plans, so a **nightly GitHub Actions job runs `pg_dump`, encrypts it, and stores it off-site**. Receipts and documents are also backed up nightly.
- **Domain:** Namecheap keeps the registration. An A record points to GoDaddy, AutoSSL issues the certificate, and SPF/DKIM records make notification emails deliverable.

---

## 5. PostgreSQL architecture

- **Neon PostgreSQL (version 17).** PostgreSQL stays, as agreed. No migration to MySQL.
- **Region:** choose the Neon region closest to the GoDaddy data centre. The PoC will measure this. Most of the latency to Sierra Leone is unavoidable, so app-to-database latency matters more.
- **Two database roles (least privilege):**
  - `oak_migrator`: runs schema migrations. Used only by CI.
  - `oak_app`: used by the running app. Can read and write data, but **cannot change the schema**, and **cannot `UPDATE` or `DELETE`** journal lines or audit log rows.
- **Extensions:** `pgcrypto` (UUIDs), `citext` (case-insensitive email), `pg_trgm` (fuzzy matching for duplicate detection and payee matching).
- **Primary keys:** UUIDv7 (time-ordered, safe to expose, and indexes well).
- **Money:** `bigint` minor units (Le 250.00 is stored as `25000`). FX rates are `numeric(20,10)`.
- **Time:** all timestamps are `timestamptz`. Transaction dates are `date`. The default time zone is `Africa/Freetown` (UTC+0, no daylight saving).
- **Integrity in the database, not just in code:** check constraints, foreign keys, a deferred trigger that rejects unbalanced journal entries, and triggers that block edits to posted entries.
- **Every related set of financial writes happens inside a single database transaction.**

---

## 6. Database schema and relationships

I reviewed every modelling area in the brief. Some are **merged** to avoid redundant tables. The table below shows where each one went.

| Brief's modelling area | Where it lives | Reason |
|---|---|---|
| Users, roles, permissions | `users`, `entity_memberships` (role per entity); permissions defined in code | Four fixed roles don't justify dynamic permission tables. A code-defined permission map is easier to test and audit. |
| Financial entities, business units | `entities`, `business_units` | |
| Financial accounts, account currencies | `financial_accounts` (one currency per account) | A USD bank account and an SLE bank account are two accounts. This keeps balances clean. |
| Ledger accounts, **categories, subcategories** | `ledger_accounts` (hierarchical) | **Categories *are* income and expense ledger accounts.** Merging them prevents a category and its ledger account from ever drifting apart. The UI simply calls them "categories". |
| Transactions, journal entries, transaction lines | `journal_entries` (header) + `journal_lines` | A user-facing transaction *is* a journal entry. Two parallel tables would duplicate the truth. |
| Transfers | `journal_entries.kind = 'transfer'` | A transfer is just an entry with no income or expense lines. No separate table is needed. |
| Inter-entity links | `entry_links` + `journal_lines.counterparty_entity_id` | |
| Budgets, budget categories | `budgets`, `budget_lines` | |
| Recurring rules | `recurring_rules`, `recurring_runs` | Also covers **bills and calendar reminders**. |
| Exchange rates | `currencies`, `exchange_rates` (append-only) | |
| Statement imports, imported records | `statement_imports`, `import_rows`, `import_profiles` | |
| Reconciliation | `reconciliations` + `journal_lines.reconciliation_id` | |
| Receipts, documents | `documents`, `document_links` | A receipt is a document of kind `receipt`. |
| Financial journal (diary) | `financial_notes` | Renamed so it is never confused with accounting journal entries. |
| Notifications | `notifications`, `notification_preferences`, `email_outbox` | |
| Audit logs | `audit_log` (append-only) | |
| AI interaction records | `ai_interactions`, `ai_conversations`, `ai_messages` | |
| *(added)* Counterparties | `counterparties` | Needed so "Received from PrimeMetrics" maps to a known internal party. |
| *(added)* Learned preferences | `categorisation_rules` | Lets the system **learn from approved corrections**. |
| *(added)* Sessions, 2FA | `sessions`, `mfa_recovery_codes` | |
| *(added)* Background jobs | `jobs` | Needed because the host can't run long requests (§3). |

### Entity-relationship overview

```mermaid
erDiagram
  users ||--o{ entity_memberships : has
  entities ||--o{ entity_memberships : grants
  entities ||--o{ business_units : contains
  entities ||--o{ ledger_accounts : owns
  ledger_accounts ||--o{ ledger_accounts : "parent of"
  entities ||--o{ financial_accounts : owns
  financial_accounts ||--|| ledger_accounts : "backed by"
  entities ||--o{ journal_entries : records
  journal_entries ||--|{ journal_lines : "balanced lines"
  journal_lines }o--|| ledger_accounts : posts_to
  journal_lines }o--o| business_units : "tagged with"
  journal_lines }o--o| entities : "counterparty entity"
  journal_entries }o--o| entry_links : "linked via"
  journal_entries }o--o| journal_entries : reverses
  journal_entries }o--o| counterparties : "payee/payer"
  journal_lines }o--o| reconciliations : "cleared in"
  financial_accounts ||--o{ reconciliations : reconciled
  financial_accounts ||--o{ statement_imports : "statements for"
  statement_imports ||--|{ import_rows : extracts
  import_rows }o--o| journal_entries : "posted as"
  documents ||--o{ document_links : attached
  document_links }o--|| journal_entries : to
  budgets ||--|{ budget_lines : has
  budget_lines }o--|| ledger_accounts : "for category"
  recurring_rules ||--o{ recurring_runs : generates
  recurring_runs }o--o| journal_entries : creates
  exchange_rates }o--|| currencies : quotes
```

### Table definitions (key columns)

All tables also have `id` (UUIDv7), `created_at`, and where relevant `created_by` and `updated_at`.

**Identity and access**

| Table | Key columns |
|---|---|
| `users` | `email citext unique`, `password_hash`, `display_name`, `totp_secret_enc`, `mfa_enabled`, `status (active/disabled)`, `failed_logins`, `locked_until` |
| `sessions` | `token_hash` (never the raw token), `user_id`, `mfa_verified`, `expires_at`, `last_seen_at`, `ip`, `user_agent` |
| `mfa_recovery_codes` | `user_id`, `code_hash`, `used_at` |
| `entity_memberships` | `user_id`, `entity_id`, `role (owner/admin/accountant/viewer)`, `business_unit_id null` (restricts an accountant to one BU) |

**Organisation**

| Table | Key columns |
|---|---|
| `entities` | `name`, `kind (personal/company)`, `base_currency = 'SLE'`, `locked_through date null` (closed periods) |
| `business_units` | `entity_id`, `code`, `name` (for example *PrimeMetrics*, *MobiCare*, *MediTrace Head Office*) |
| `counterparties` | `entity_id null`, `name`, `aliases text[]`, `internal_entity_id null`, `internal_business_unit_id null` |

**Ledger**

| Table | Key columns |
|---|---|
| `ledger_accounts` | `entity_id`, `parent_id`, `code`, `name`, `type (asset/liability/equity/income/expense)`, `system_role null` (for example `intercompany`, `owner_capital`, `opening_balance_equity`, `fx_gain_loss`), `is_hidden`, `archived_at` |
| `financial_accounts` | `entity_id`, `ledger_account_id unique`, `name`, `kind (bank/mobile_money/cash/card/other)`, `provider` (for example *Orange Money*, *Africell Money*, a bank name), `currency`, `last4`, `low_balance_threshold_minor`, `archived_at` |
| `journal_entries` | `entity_id`, `entry_date`, `kind (income/expense/transfer/inter_entity/refund/reversal/opening_balance/adjustment)`, `status (draft/posted)`, `description`, `counterparty_id`, `source (manual/ai_text/import/recurring)`, `idempotency_key` (unique per entity), `reverses_entry_id null`, `reversed_by_entry_id null`, `link_id null`, `posted_at`, `posted_by` |
| `journal_lines` | `entry_id`, `ledger_account_id`, `business_unit_id null`, `amount_minor bigint` (signed: debit positive, credit negative, in the line's own currency), `currency`, `fx_rate numeric(20,10)`, `base_amount_minor bigint` (SLE), `exchange_rate_id null`, `counterparty_entity_id null`, `counterparty_business_unit_id null`, `reconciliation_id null`, `memo` |
| `entry_links` | `link_type (owner_salary/capital_contribution/owner_drawing/loan/reimbursement/bu_recharge)`, `description` |

**Currency**

| Table | Key columns |
|---|---|
| `currencies` | `code` (SLE, USD, GBP, EUR, …), `name`, `minor_units` |
| `exchange_rates` | `currency`, `rate_to_sle numeric(20,10)`, `effective_at`, `source (manual/bank_of_sierra_leone/api)`, `supersedes_id null`, `reason` — append-only, so a manual correction adds a new row and the history is preserved |

**Operations**

| Table | Key columns |
|---|---|
| `budgets` / `budget_lines` | `entity_id`, `business_unit_id null`, `period_month`, `currency` / `budget_id`, `ledger_account_id`, `amount_minor`, `alert_thresholds int[]` (for example `{80,100}`) |
| `recurring_rules` | `entity_id`, `template jsonb` (validated entry template), `schedule` (RFC 5545 RRULE subset), `mode (remind/draft/auto_post)`, `next_occurrence`, `ends_on`, `is_bill`, `active` |
| `recurring_runs` | `rule_id`, `occurrence_date`, `entry_id null`, `status` — **unique (`rule_id`, `occurrence_date`)** so a cron job running twice can never post twice |
| `statement_imports` | `financial_account_id`, `document_id`, `format (pdf/csv/xlsx/image)`, `profile_id null`, `period_start/end`, `stated_opening_minor`, `stated_closing_minor`, `status`, `balance_check_passed` |
| `import_rows` | `import_id`, `row_index`, `raw jsonb`, `txn_date`, `description`, `amount_minor`, `running_balance_minor`, `suggestion jsonb`, `confidence`, `duplicate_of_line_id null`, `status (pending/approved/rejected/posted)`, `entry_id null` |
| `import_profiles` | `provider`, `column_map jsonb`, `date_format`, `amount_convention` — reusable mappings per bank or mobile-money format |
| `reconciliations` | `financial_account_id`, `import_id null`, `period_end`, `statement_closing_minor`, `ledger_closing_minor`, `difference_minor`, `status`, `completed_by/at` |
| `documents` / `document_links` | `entity_id`, `kind (receipt/statement/invoice/other)`, `storage_key`, `filename`, `mime`, `size`, `sha256` (deduplication) / `document_id`, `entry_id` |
| `financial_notes` | `entity_id`, `user_id`, `note_date`, `body`, `tags text[]`, `entry_id null` |
| `categorisation_rules` | `entity_id`, `match (keyword/payee/regex)`, `pattern`, `ledger_account_id`, `financial_account_id null`, `business_unit_id null`, `source (learned/manual)`, `times_applied`, `times_overridden` |
| `jobs` | `type`, `payload jsonb`, `status`, `attempts`, `run_after`, `locked_until`, `last_error` |

**Communication, audit and AI**

| Table | Key columns |
|---|---|
| `notifications` | `user_id`, `entity_id`, `type`, `title`, `body`, `data jsonb`, `dedupe_key unique`, `read_at` |
| `notification_preferences` | `user_id`, `type`, `channel (in_app/email)`, `enabled`, `schedule jsonb`, `threshold jsonb` |
| `email_outbox` | `to`, `subject`, `html`, `status`, `attempts`, `sent_at` |
| `audit_log` | `bigserial id`, `at`, `user_id`, `entity_id`, `action`, `object_type`, `object_id`, `before jsonb`, `after jsonb`, `ip`, `request_id` — insert-only for `oak_app` |
| `ai_interactions` | `user_id`, `kind (extract/chat/import/summary)`, `model`, `input_tokens`, `output_tokens`, `cost_usd_micros`, `latency_ms`, `request_summary jsonb`, `response jsonb`, `validation_result`, `outcome (approved/edited/rejected/failed)` |
| `ai_conversations` / `ai_messages` | Assistant chat history, including tool calls and their results |

---

## 7. Financial ledger design

### 7.1 Double-entry internally, simple on the surface

Each posted entry has two or more lines, and **the SLE amounts of its lines always sum to zero**. A deferred constraint trigger enforces this at commit time. The user only ever sees "Income", "Expense", "Transfer" and balances. The debits and credits stay under the hood.

| User action | Lines created |
|---|---|
| Expense: Le 250 fuel from Orange Money | Dr *Transport › Fuel* 250 · Cr *Orange Money* 250 |
| Income: Le 5,000 salary into Bank A | Dr *Bank A* 5,000 · Cr *Salary income* 5,000 |
| Transfer: Bank A → Orange Money Le 1,000 | Dr *Orange Money* 1,000 · Cr *Bank A* 1,000 |
| Opening balance: Bank A starts at Le 12,000 | Dr *Bank A* 12,000 · Cr *Opening balance equity* 12,000 |

**Why transfers can never inflate income or expenses:** income and expense reports sum only lines on income/expense ledger accounts. A transfer has no such lines. This is structural, not a filter someone could forget to apply.

### 7.2 Account balances: calculation and reconciliation

- **Balance = `SUM(amount_minor)`** of posted lines on the account's ledger account, up to a given date. There is **no stored running balance in V1**, so there is nothing that can drift out of sync. With an index on `(ledger_account_id, entry_date)`, this stays fast for hundreds of thousands of lines, far beyond a personal-and-small-business volume.
- If performance ever requires it, a **monthly snapshot table** can be added, along with a nightly job that checks each snapshot equals the full sum.
- **Reconciliation:** the user enters (or an import supplies) the statement's closing balance. OAK compares it with the ledger balance at that date, lists unmatched statement rows and uncleared ledger lines, and records the result. Cleared lines get a `reconciliation_id` and become **locked**. Changing one requires a reversal, which re-opens that reconciliation for review.

### 7.3 Corrections, refunds, reversals

- Posted entries and lines **cannot be updated or deleted** (database trigger plus role grants).
- **Edit a posted transaction:** OAK creates a *reversal* (an exact mirror image linked by `reverses_entry_id`) plus a corrected new entry, all in one database transaction. The UI shows it as one edited item, with full history available.
- **Refund:** a new entry linked to the original expense, reducing that category's spending in the period the refund was received.
- **Closed periods:** `entities.locked_through` prevents back-dated changes into reconciled or reported months. Corrections are posted in the open period instead.
- **Every change** writes an `audit_log` row with before and after values.

### 7.4 Duplicate prevention

1. **Double-submit protection:** the client creates an `idempotency_key` when the preview opens. The database enforces it as unique, so a double tap or network retry can't post twice.
2. **Likely-duplicate warning:** same account and amount, a date within ±3 days, and a similar description (`pg_trgm`). The user sees a warning, but it doesn't block them.
3. **Import duplicates:** the same checks run against both posted lines and other rows in the same import.

### 7.5 Entities, business units and inter-entity transactions

**Structure:** two legal-level entities (**Personal**, **MediTrace Limited**), each with its own set of ledger accounts. **PrimeMetrics** and **MobiCare** are **business units**, meaning tags on MediTrace's journal lines.

*Why business units rather than separate entities:* they share MediTrace's legal identity and, usually, its bank accounts. Modelling them as tags gives full per-unit reporting without forcing an intercompany entry for every shared cost. If either one becomes a separate company later, it can be promoted to an entity through a migration. (See question Q2.)

**Linked transactions between Personal and MediTrace.** One business event creates **two entries, one per entity**, in one database transaction. They share an `entry_links` row, and the intercompany lines carry `counterparty_entity_id`.

*Example: MobiCare pays the owner a Le 3,000 salary.*

| Entity | Lines |
|---|---|
| MediTrace | Dr *Salaries – owner* 3,000 `[BU: MobiCare, counterparty: Personal]` · Cr *MediTrace Bank* 3,000 |
| Personal | Dr *Personal Bank* 3,000 · Cr *Salary – MediTrace* 3,000 `[counterparty: MediTrace]` |

- **Personal view:** income of 3,000. **MediTrace and MobiCare view:** expense of 3,000. Both are correct on their own.
- **Consolidated view:** lines whose `counterparty_entity_id` is *inside* the consolidation scope are **eliminated**. The salary expense and salary income disappear. The cash lines remain, and they net to zero (one bank account −3,000, the other +3,000). Consolidated cash is unchanged, which is right, because the money never left the group.

**Owner putting money into the business, or taking it out:** the user picks the type when recording it: *capital contribution*, *loan to the business*, or *reimbursement*. Each maps to the correct hidden intercompany or equity accounts and is eliminated in consolidation the same way.

**Between business units** (for example, MobiCare covers a PrimeMetrics cost): a single MediTrace entry with lines tagged `counterparty_business_unit_id`. Business-unit reports show the recharge. MediTrace's company totals eliminate it.

### 7.6 Multi-currency

- Each line stores the **original amount and currency**, the **rate used**, the **SLE amount**, and a reference to the `exchange_rates` row, which holds the source and timestamp.
- **Rate selection:** the latest rate effective at the transaction date. The user can override it in the preview. Overrides are audited.
- **Cross-currency transfer** (USD account → SLE account): the effective rate comes from the two amounts the user actually moved. Both lines carry the same SLE value, so the entry balances without needing an FX gain or loss line.
- **Reporting:** account balances are always shown **in the account's own currency**. SLE totals convert using the rate at the report date and are clearly labelled "SLE equivalent at rate of [date]". **Amounts in different currencies are never added together without conversion.**
- **Rate sources:** manual entry is always available. Automatic rates can come from a free FX API as a *suggestion* that the owner confirms. I couldn't confirm a reliable free API for the official Bank of Sierra Leone rate, so this needs checking (Q6).
- **Rounding:** banker's rounding to the currency's minor unit, done in one tested function.

---

## 8. AI integration architecture

### 8.1 Principles

- AI gets **no database credentials and runs no free-form SQL**. It only calls a fixed set of **read-only backend tools**, and each one checks the user's permissions.
- **Every AI output is validated** with Zod before anything happens. References (accounts, categories, entities) must resolve to real IDs the user is allowed to access, otherwise the output is rejected.
- **AI never posts, edits or deletes** financial records, and never moves money. Posting is always a separate, human-approved API call.
- **Data minimisation:** send only the context a task needs, with account numbers masked. The Claude API doesn't use customer data to train models by default.

### 8.2 Natural-language transaction engine

```mermaid
sequenceDiagram
  participant U as Owner
  participant API as OAK API
  participant P as Pre-parser
  participant C as Claude
  participant DB as Postgres
  U->>API: "Received Le 5,000 from PrimeMetrics as salary"
  API->>P: deterministic parse (amounts, dates, currency, learned rules)
  API->>DB: load context (accounts, categories, counterparties, rules) — scoped to user
  API->>C: text + context + JSON schema (structured output)
  C-->>API: proposed transaction(s) + confidence + missing fields
  API->>API: Zod validation · resolve IDs · amount must appear in text · duplicate check
  API-->>U: Preview card (editable) + clarification questions
  U->>API: Approve (with idempotency key)
  API->>DB: one DB transaction: entries + lines (+ linked entry) + audit row
  API->>DB: record correction → update categorisation_rules
  API-->>U: Posted ✓ (new balances)
```

**Extraction output** (simplified): `intent` (`record` / `question` / `unclear`), plus a **list** of proposed transactions (one sentence can describe two). Each has `type`, `amount` (as a string), `currency`, `date`, `entity_ref`, `business_unit_ref`, `account_ref | null`, `category_ref`, `counterparty`, a per-field `confidence`, `missing_fields[]`, and a `clarifying_question`.

**Safeguards against silent guessing**

- **The amount must appear in the user's text.** The pre-parser extracts every number. If Claude's amount isn't one of them, the proposal is rejected. This blocks invented amounts.
- **Account and entity:** if confidence is below the threshold, or more than one account fits, the field is left **empty and highlighted** for the user to choose. "Personal" is the default entity only when no business is mentioned, and the preview shows it clearly.
- **Internal parties:** "from PrimeMetrics" matches an internal counterparty, so OAK proposes a **linked inter-entity transaction** and shows both sides.
- **Dates:** "today" and "yesterday" resolve on the server using the `Africa/Freetown` time zone, not by the model.
- **Learning:** when the owner corrects a field, OAK updates `categorisation_rules`. Those rules are applied deterministically first and passed to Claude as hints next time. Approved and edited outcomes are logged so accuracy can be measured.

### 8.3 Financial assistant (analyst, adviser, planner)

Built on the **Messages API with tool use, with the conversation loop running on our own server**. I considered Anthropic's Managed Agents (a hosted agent service), but every tool here is a call into OAK's own database, so hosting the loop ourselves is simpler, cheaper and keeps the data flow under our control.

**Read-only tools** (each enforces entity permissions and row limits):

| Tool | Returns |
|---|---|
| `get_balances` | Balances per account, in native currency and as an SLE equivalent |
| `query_transactions` | Filtered list or aggregate (by period, entity, BU, category, counterparty), grouped by month or category |
| `compare_periods` | Change between two periods by category |
| `get_budget_status` | Budgeted, spent, remaining, percent used |
| `get_recurring_commitments` | Upcoming bills, salaries and subscriptions |
| `forecast_cash` | **Deterministic** projection from balances + recurring rules + averages (the code calculates it, not the model) |
| `plan_savings` | Monthly amount needed for a target (deterministic) |
| `check_affordability` | Projected balance after a purchase, against upcoming commitments |

**Labelled answers.** Every number the assistant shows comes back in a structured `figures[]` list tagged **Actual**, **Calculated**, **Estimate**, **Forecast**, or **Recommendation**, with a link to the tool call it came from. The server checks that each *Actual* or *Calculated* figure matches a tool result before displaying it. The UI shows a badge on each figure. If data is missing, the assistant must say so. Answers are streamed so the owner sees progress.

### 8.4 Statement imports

| Format | Extraction method | Checks before review |
|---|---|---|
| CSV / Excel | Deterministic parsing with a saved `import_profile` per provider. Claude only suggests the column mapping the first time a new format appears. | Column types, dates parse correctly |
| PDF | Claude document input with a structured row schema | **Balance proof:** opening balance + sum of rows must equal closing balance, and each row's running balance must agree |
| Image / scan | Claude vision with the same schema | Same balance proof. Low-confidence rows are flagged. |

Imports run as **background jobs** (§3). The review queue then shows category suggestions, duplicate flags and confidence for every row. **Nothing is posted until the owner approves it.** Each row keeps a link to its source document and row number for traceability.

### 8.5 Proactive intelligence

Daily, weekly and monthly jobs calculate the metrics **in code**: budget utilisation, unusual spending (for example, a category more than 2× its 90-day median), low balances, and upcoming bills. Claude then **writes only the narrative** from those verified numbers, and the same figure validation applies. If Claude is unavailable, the notification is still sent with the plain numbers.

### 8.6 Model choice

The default is **Claude Opus 5.5** (`claude-opus-5-5`). It is the most capable current general model, and its price ($4 per million input tokens, $20 per million output tokens) is reasonable at OAK's volume. Extraction uses a low effort setting; the assistant uses medium. A cheaper model such as **Claude Haiku 5.5** could handle extraction and categorisation at roughly 1/40th of the cost. That's a cost-versus-quality decision for the owner (Q7). We should measure it on real examples before switching.

---

## 9. Security architecture

| Area | Design |
|---|---|
| Authentication | Email + password (scrypt, per-user salt, with parameters reviewed yearly) plus **mandatory TOTP 2FA** for owner and admin roles, with one-time recovery codes. Account lockout and throttling on failed attempts. |
| Sessions | Random 256-bit token in an `HttpOnly; Secure; SameSite=Lax` cookie. Only a hash is stored in Postgres. Idle timeout (30 minutes) and absolute timeout. Sensitive actions require re-authentication. A "log out all devices" option. |
| CSRF | Same-site cookies plus a CSRF token required on every state-changing request. |
| Authorisation | Every service function receives an `AuthContext`. A single authorisation module decides access for each entity and business unit, so a PrimeMetrics accountant cannot see Personal or MobiCare data. **Automated tests check every endpoint against every role.** PostgreSQL row-level security is planned as a second layer for Phase 4, when additional users arrive. |
| Input validation | Zod on every request body, query string and AI output. Parameterised SQL only, through Drizzle. |
| XSS | React escapes output by default. Strict Content-Security-Policy. Assistant markdown is sanitised before display. |
| Headers | HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, frame-ancestors none. |
| Rate limiting | Stored in Postgres, because Passenger may run several processes and in-memory counters would be unreliable. Separate limits for login, AI and uploads. |
| File uploads | Allow-list of types checked by file signature (not just the extension), size limits, random storage names, stored outside the web root, downloaded only through authorised endpoints with `Content-Disposition: attachment`. |
| Secrets | Stored only in environment variables (cPanel) and GitHub Actions secrets. Nothing in the frontend bundle. The TOTP secret is encrypted with a key held separately from the database. Rotation steps are documented. |
| Database | Least-privilege roles (§5). TLS to Neon. The app role can't alter the schema or delete ledger or audit rows. |
| Audit | Append-only audit log covering every financial write, login, permission change, rate override and export. |
| Backups and recovery | Nightly encrypted `pg_dump` plus a file backup, kept for 30 days. A **restore drill each quarter** into a Neon branch. A written runbook with a target of under 1 day of data loss and under 4 hours to recover. |
| Dependencies | Lockfile, Dependabot, and `npm audit` in CI. |

---

## 10. UI/UX page structure

**Global layout**

- **Scope switcher** at the top of every page: *Consolidated · Personal · MediTrace · PrimeMetrics · MobiCare*. It only lists the entities the user is allowed to see.
- **Quick-add bar** ("Tell OAK what happened…") on every screen. On mobile it's a floating action button. Keyboard shortcut `⌘K` / `Ctrl+K`.
- **Desktop:** collapsible sidebar. **Mobile:** bottom tab bar (*Overview · Transactions · ＋ · Assistant · More*).
- **Theme:** dark by default (navy and charcoal, emerald highlights, subtle blue and purple accents), plus a light theme. Figures use tabular numbers so columns line up. Charts are colour-blind safe.
- **Demo data:** shown only in development and on a demo account, behind a persistent "DEMO DATA" banner. **Production starts empty**, with an onboarding wizard (create accounts, enter opening balances).

| Page | Contents |
|---|---|
| **Overview** | Cash position by account, this month's income vs. expenses, budget health, upcoming bills (next 14 days), recent activity, latest AI insight |
| **Personal / Business** | The same dashboard filtered to that entity or business unit, plus a per-unit comparison on the Business page |
| **Transactions** | Searchable, filterable list (date, account, category, BU, amount, source). Detail drawer showing lines, links, attachments and history. Edit (as reversal plus correction), refund, attach receipt. |
| **Accounts** | Account cards with native-currency balances and SLE equivalent, balance history, reconcile button, opening-balance setup |
| **Budgets** | Monthly budget grid by category and BU: budgeted, spent, remaining, percent, over-budget amount. Alert thresholds. |
| **Analytics** | Trends over time, category breakdowns, period comparison, top counterparties, cash flow |
| **AI Assistant** | Chat with streamed answers, figure badges (Actual, Forecast…), suggested questions, links into the underlying transactions |
| **Calendar** | Month view of bills, recurring income and expenses, budget periods and reminders |
| **Documents** | Receipts and statements, the import wizard, the review queue, reconciliation |
| **Reports** | Income, expense, cash flow, account, budget, business unit and consolidated reports, exported as PDF, Excel or CSV |
| **Settings** | Profile, security (2FA, sessions), entities and BUs, categories, counterparties, learned rules, currencies and rates, notifications, users and roles (Phase 4), audit log |

---

## 11. Development roadmap

Each phase ends with its tests passing and the owner signing it off before the next one begins. Time estimates assume focused, AI-assisted development with the owner reviewing weekly. Treat them as rough guides.

| Phase | Scope | Exit criteria | Estimate |
|---|---|---|---|
| **0. Validation** | Hosting PoC (§3), repository and CI skeleton, Neon project and roles, design tokens | PoC report reviewed. Hosting decision confirmed. | 1 week |
| **1. Foundation** | Auth + 2FA, entities/BUs, ledger accounts and categories, financial accounts, opening balances, journal engine (posting, reversal, transfers, inter-entity links, FX), NL entry with preview and approval, transactions UI, Overview dashboard, audit log, PWA shell, deploy pipeline, backups | All ledger-integrity tests green. Owner records a real week of transactions on production. | 5–7 weeks |
| **2. Financial operations** | CSV/Excel/PDF/image imports, review queue, reconciliation, budgets, recurring rules + cron, calendar, documents and receipts, financial notes | Real statements from each of the owner's providers import and reconcile to the cent | 4–6 weeks |
| **3. AI intelligence** | Assistant with tools, forecasting, affordability and savings planning, proactive summaries, alerts, email notifications, automated reports and exports | Assistant evaluation set passes. Every figure is traceable to a tool result. | 4–5 weeks |
| **4. Refinement** | User invitations, role management UI, row-level security, advanced analytics, additional integrations | Permission test matrix green for all roles | 3–4 weeks |

**Phase 1 internal order:** money and ledger core library (pure functions, heavily tested) → schema and migrations → auth → account setup → manual entry → NL entry → dashboard → deploy. **The ledger core comes before any UI**, because everything else depends on it.

---

## 12. Testing strategy

| Level | Tooling | What it covers |
|---|---|---|
| Unit | Vitest | Money arithmetic, rounding, FX conversion, balance calculation, elimination logic, RRULE expansion, duplicate scoring, permission map |
| Property-based | `fast-check` | Random sequences of entries always balance. Balance always equals the sum of lines. Reversal plus original always nets to zero. |
| Integration | Vitest + real Postgres (CI service container / Neon branch) | Posting inside DB transactions, triggers that block edits, idempotency, concurrent double-submit, imports end to end |
| API and security | Vitest + supertest-style requests | Every endpoint × every role × every entity. CSRF, rate limits, upload validation. |
| AI | Recorded fixtures + an **evaluation set** of 100+ real-style sentences and statements (including Krio-influenced phrasing and "Le" formats) | Extraction accuracy per field, refusal to guess, amount-in-text guard, figure validation. Run on every prompt change. |
| End-to-end | Playwright (desktop + iPhone + Android viewports) | Onboarding, NL entry → approve → balance updates, import → review → reconcile, reports |
| Performance | k6 or autocannon against staging | Dashboard and report response times with 5 years of synthetic data |

**Required financial-integrity scenarios (automated, blocking in CI):**

1. **Transfer of SLE 1,000 from Bank A to Orange Money:** Bank A −1,000, Orange Money +1,000, income unchanged, expenses unchanged.
2. **MobiCare salary to the owner:** MediTrace and MobiCare expense +3,000, Personal income +3,000, entries linked, consolidated income and expenses both unchanged, consolidated cash unchanged.
3. Editing a posted entry produces a reversal plus a correction. Balances are correct, and the audit trail shows both.
4. Refund reduces category spending. A USD expense converts at the stored rate. Mixed currencies are never summed raw.
5. Same idempotency key submitted twice results in exactly one entry.
6. Recurring cron run twice for the same date results in exactly one entry.
7. Statement whose rows don't reconcile to its closing balance is flagged and can't be bulk-approved.
8. A PrimeMetrics accountant gets "forbidden" (403) on every Personal and MobiCare endpoint and AI tool.

---

## 13. Technical risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | GoDaddy shared hosting limits (process kills, timeouts, blocked ports, buffering) | **Medium–High** | High | PoC first. Serverless driver over 443. Cron instead of in-process schedulers. Background jobs. Hono enables a switch to Cloudflare Workers within days. |
| 2 | AI misreads a transaction | Medium | High | Validation, amount-in-text guard, preview and approval, never auto-post, evaluation set |
| 3 | Statement formats vary widely between banks and mobile-money providers | High | Medium | Provider profiles, the balance-proof check, review queue. Needs sample statements from the owner (Q5). |
| 4 | Exchange-rate data for SLE is unreliable or not automatable | Medium | Medium | Manual rates are a first-class feature. Every conversion stores its rate and source. |
| 5 | Data loss or a bad migration | Low | Very high | Neon branch rehearsals, nightly off-site backups, quarterly restore drills, immutable ledger |
| 6 | Credential leak (API key, database URL) | Low | Very high | Server-only secrets, least-privilege roles, rotation runbook, secret scanning in CI |
| 7 | Latency from Sierra Leone to US-hosted servers | High | Low–Medium | PWA caching, small payloads, optimistic UI only for non-financial actions |
| 8 | Scope size (20 modules) | High | Medium | Strict phase gates. Phase 1 must be in daily use before Phase 2 starts. |
| 9 | Cold starts after idle shutdown | High | Low | Service-worker cache. A keep-warm cron ping if the PoC shows slow starts. |

---

## 14. Estimated operating costs

These are monthly estimates for one owner. AI costs use the list prices for Claude Opus 5.5 ($4 per million input tokens, $20 per million output tokens, cached input $0.20 per million).

| Item | Estimate | Notes |
|---|---|---|
| GoDaddy Deluxe | Already paid | |
| Namecheap domain | About $1/month | Already planned |
| Neon PostgreSQL | **$0** on the Free plan to start. Roughly $5–20/month on a paid plan. | V1 data volume fits the free tier. A paid plan buys longer point-in-time restore and no compute caps. **Check current prices on neon.com.** |
| Backups | $0 | GitHub Actions plus free object storage (for example, Cloudflare R2's 10 GB free tier) |
| Email | $0 | cPanel SMTP. A free tier of a transactional email service if deliverability is poor. |
| Error monitoring | $0 | Sentry free tier (optional) |
| **Claude API — NL entry** | About $10 | About 30 entries a day at roughly $0.01 each |
| **Claude API — assistant** | About $15–25 | About 10 questions a day at roughly $0.05–0.08 each (multiple tool calls) |
| **Claude API — imports** | About $2–5 | About 10–20 statements a month at $0.10–0.25 each |
| **Claude API — summaries** | About $1–3 | Daily, weekly and monthly narratives |
| **Total** | **About $30–45/month** (mostly AI) | Using Claude Haiku 5.5 for extraction and imports would cut the AI share by roughly $10–15. A monthly AI spending cap and a usage meter will be built into Settings. |

If the PoC forces the fallback, Cloudflare Workers adds **$0–5/month**.

---

## 15. Decisions needed from the owner

| # | Question | My recommendation |
|---|---|---|
| **Q1** | **Where should OAK's code live?** The `OAK` branch was created from **MobicareSL**, which currently holds the *Sierra Leone Maps* research project. Mixing two products in one repository causes confusion and access problems later. | Create a **dedicated private repository** (for example `oak`). I can create it if you ask. This proposal is on the `OAK` branch for now. |
| **Q2** | Should PrimeMetrics and MobiCare stay as **business units** under MediTrace, or are either of them separate legal companies with their own bank accounts and filings? | Business units, as the brief assumes, unless they're registered separately |
| **Q3** | Do you approve the stack (React SPA + Hono API in TypeScript, Drizzle, Neon serverless driver)? | Yes. It's portable and light on shared hosting. |
| **Q4** | Can you run the **hosting PoC** with my instructions, or add SFTP/SSH deploy credentials as GitHub Actions secrets? And if the PoC fails, do you accept **Cloudflare Workers** ($0–5/month) as the fallback? | Run the PoC first. Pre-approve the Cloudflare fallback so a failure doesn't stall the project. |
| **Q5** | Which **banks and mobile-money providers** do you use (for example Orange Money, Africell Money, specific banks)? Can you share **anonymised sample statements** in each format? | Needed before Phase 2 import work begins |
| **Q6** | Which **exchange rate** should be official for OAK: Bank of Sierra Leone rates, the rate your bank actually gives you, or manual entry? | Manual entry plus the actual rate used for each transaction. Automated suggestions can be added later. |
| **Q7** | AI model: **Claude Opus 5.5 for everything** (best quality, about $30–45/month), or **Claude Haiku 5.5 for extraction and imports** (cheaper, quality to be measured)? Do you want a monthly AI spending cap? | Start on Opus 5.5, measure with the evaluation set, then decide. Set a cap, for example $60/month. |
| **Q8** | Which email address should notifications come from? Is the OAK domain registered yet (for example `oak.<yourdomain>`)? | A subdomain of a domain you already own |
| **Q9** | Should **2FA be mandatory** from day one? | Yes, for owner and admin |

---

*Next step after approval: Phase 0 (hosting PoC and project skeleton). No product code will be written until this proposal is approved.*
