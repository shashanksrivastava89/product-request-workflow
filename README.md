# Product Request Workflow

A bilingual (Japanese and English) workflow application for a regional sales organisation's product requests: sales samples, installation units, claim replacements, QC units, and product returns with credit and debit memos. Each request type has its own approval chain, built at submit time from rules and matrices held in the database.

> **About this repository.** Built for a Fortune-500 life-sciences company. This public copy is anonymised: the client's name and branding are replaced with "Acme", and every person, customer, product, price, address and identifier in the seed data is synthetic. Credentials and deployment runbooks are removed.

## My role: a brownfield takeover

I inherited this application after its original developer had left. The sample-request flows existed. The return and credit-memo flow was partly built: the backend endpoints and approval-path logic for returns were in place, but the return inbox, pending and approved pages were static stubs and the return wizard never submitted to the backend.

My work, with Claude Code and Cursor:

- Recovering the working state: reconciling the diverged `main` and `return` branches, verifying both production builds, and running the app end to end locally.
- Completing the return and credit-memo flow and taking it to user testing on the AWS UAT environment.
- Adding bulk import and update for the return approval mapping.
- Completing the partly built service review step for service returns, and changes to the return approval emails and request display rules requested during UAT.

The other features below describe the application as a whole. Several of them predate my involvement.

## The problem

Each request type had its own paper or Excel form, approval chain and owners. Sales reps re-typed customer and product details. Approvers could not see the history. Returns and credit memos were reconciled by hand against the ERP.

## What it does

- **One wizard, five request types.** `ZSAM` (sales promotion sample), `ZNC` (installation), `ZNCCLAIM` (claim replacement, with attachments), `ZINT` (QC test) and `RETURN` (product return with credit or debit memo). Each type has its own fields, completeness rules and reference numbering.
- **Approval chains from database rules.** `approval_chain_config` holds per-type levels with conditions (`ALWAYS`, `AMOUNT_LTE`, `AMOUNT_GT`, `SERVICE_ONLY`). Per-type matrices map each requester to their approvers.
- **Approve from email.** Each approval step carries its own token with a 30-day expiry, so approvers can decide from the email link.
- **Review-window edits.** A reviewer can correct a request. Every change is stored as a field diff, the first edit keeps a full snapshot so all corrections can be discarded, and downstream approvers see the diff.
- **Bulk import.** Admins import customers, products, users and the five matrix sheets in two phases: validate with no writes, then upsert.
- **Bilingual UI and email** in Japanese and English, with print and email views of each form.
- **Offboarding.** People who leave are offboarded with their approvals reassigned.

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        SPA[React 18 + Vite + Tailwind<br/>react-hook-form + zod]
        MSAL[MSAL<br/>Entra ID redirect flow]
    end
    subgraph Edge["nginx (frontend image)"]
        NG[Serves SPA<br/>proxies /api<br/>security headers]
    end
    subgraph API["Express + TypeScript (backend image, non-root)"]
        AUTH[Auth middleware<br/>Bearer token verified via JWKS]
        APR[approval.service<br/>chain builder + state]
        IMP[Import pipeline<br/>validate, then upsert]
        MAIL[email.service<br/>Graph first, SMTP fallback]
    end
    DB[(PostgreSQL<br/>Prisma, 30 migrations)]
    SPA --> NG --> AUTH --> APR & IMP
    MSAL -.-> SPA
    APR --> MAIL
    APR & IMP --> DB
    MAIL --> GR[Microsoft Graph mail]
```

### The approval engine

`backend/src/services/approval.service.ts` builds the chain when a request is submitted:

1. Load the `approval_chain_config` rows for the request type.
2. Load the requester's row from that type's approval mapping.
3. For each config row, evaluate the condition (for example, extra approvers above an amount threshold) and resolve the approver from the mapping.
4. Drop self-approvals and repeated approvers, then renumber to a gapless sequence.
5. Create one `approvals` row per level, each with its own token, and notify level 1.

On each decision the chain advances. On final approval, an order-taking hand-off email is routed by business unit. Super approvers can act on another person's step, and the acting user is recorded so the audit stays accurate.

### Data model choices

These come from [`ARCHITECTURE.md`](ARCHITECTURE.md) §3.

- All five request types live in one `sales_forms` table. Return-specific columns are nullable on it rather than in a side table, so approval emails, approval pages and exports keep working with no extra join.
- `isSuperApprover` and `isServiceAdmin` are flags, not roles, because the same people also raise requests.
- A person holds one requester row per team, deliberately not unique on `userId`.
- Master data keeps `*_history` tables with full row snapshots and a field-level diff.

## Tech stack

| Layer | Technology |
|---|---|
| Front end | React 18, TypeScript, Vite, React Router, Tailwind CSS, react-hook-form, zod, axios |
| Browser auth | `@azure/msal-browser` and `@azure/msal-react` (Entra ID) |
| API | Node.js, Express 4, TypeScript |
| Server auth | Entra bearer token verified against JWKS (`jwks-rsa`, `jsonwebtoken`); password login disabled |
| Data | Prisma 6, PostgreSQL |
| Email | Microsoft Graph (app-only) with Nodemailer SMTP fallback; a `MAIL_TEST` mode routes UAT mail safely |
| Files | `multer` with magic-byte checks; `xlsx` for parsing; chunked uploads |
| Delivery | Docker multi-stage images (nginx front end, non-root Node back end) with health checks; Docker Compose |
| Hosting | AWS, behind AWS WAF, as described in `ARCHITECTURE.md` §8 |

## Security

- **Authentication.** Entra ID through MSAL in the browser. The server verifies bearer tokens against Entra's signing keys. Password login is disabled.
- **Authorisation.** Nine roles plus two capability flags, enforced by server guards (`requireProvisionedUser`, `authorize`, a read-only guard for customer support, bearer-only admin import) and mirrored by route guards in the SPA.
- **Unauthenticated surface.** Only the token-based approval routes.
- **Uploads.** Files are magic-byte checked before use. Chunked upload sessions get server-generated IDs bound to the uploading user, because a client-supplied ID would be a path traversal risk. Chunking exists because the WAF rejects large request bodies.
- **Headers.** nginx restates security headers at the location level, because a location-level `add_header` replaces the server-level set.

## Running locally (synthetic data)

```bash
docker compose up -d                       # local PostgreSQL
cd backend && npm install && cp .env.example .env 2>/dev/null; npx prisma migrate deploy && npx prisma db seed && npm run dev
cd .. && npm install && npm run dev
```

The requester and approver mappings (`requesters_mapped.json`, `zsamm_approval_mapping.json`) and the customer lists in `src/data/` are synthetic.

## Tests

| Suite | Result on this public copy |
|---|---|
| Backend unit tests (import parser, product validation, product-sync diff and run-rows, offboarding, SSO claims, zip) | 7 of 7 test files pass |
| Frontend unit test (`node --test`) | 8 of 8 passed |

Test coverage is thin. Most verification in the inherited codebase was done through `backend/scripts/` checks and manual UAT.

## License

MIT. See [LICENSE](LICENSE). Architecture notes are in [`ARCHITECTURE.md`](ARCHITECTURE.md).
