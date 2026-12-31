# Ledgerline — Design Spec

Personal expense/ledger tracker. KMP client (Android-first), optional
self-hosted sync server. This document is the source of truth for schema,
API, and architecture decisions — any implementation work should match this,
and any change to this design should update this file in the same PR.

## 1. Feature overview

- Offline-first: with no sync server configured, all data stays on-device,
  full history available locally, totals computed directly.
- With a sync server configured: device keeps only a recent window of
  transactions locally (paginated on scroll), but account totals/balances
  are always correct regardless of how much history is cached.
- Transactions are entered manually only (no bank integration).
- Users create arbitrary **institutions** (bank, card, savings, gold,
  anything — free-text type, no fixed enum).
- Four transaction types: `expense`, `income`, `transfer` (between two
  institutions), `no-op` (zero-value marker/note).
- Server is self-hostable: a Docker container, point at a port, done.
- Three auth tiers: `user` (pushes directly), `service_account` (any write
  goes to an approval queue, regardless of scope — designed so an AI agent
  can be the one driving a service account), `admin` (minimal: create a
  user, deactivate/reactivate a user, permanently delete an already-
  deactivated user, toggle whether new registrations are allowed).

## 2. Build order

1. **P1** — shared KMP domain model + Room schema (client-side, no server).
2. **P2** — offline-only MVP app (Compose UI: manage institutions, enter
   transactions, scroll list, running totals). Fully usable with zero server.
3. **P3** — Ktor server skeleton, Postgres, `user` auth only, basic CRUD.
   Proves the client↔self-hosted round trip before adding governance.
4. **P4** — real sync protocol: push/pull, pagination, checkpoint+delta
   balances.
5. **P5** — service accounts, API keys, approval workflow, admin actions.
6. **P6** — actual AI-agent integration as a service-account consumer,
   polish.

## 3. Stack

- **Client:** Kotlin Multiplatform, Android-first (structured so iOS/Desktop
  can be added later without rework), Room for local persistence, Compose UI.
- **Server:** Ktor, PostgreSQL with Row-Level Security, packaged for Docker.
- **Auth:** JWT access token (short-lived) + refresh token with **sliding**
  expiry and rotation (every successful refresh issues a new refresh token
  and invalidates the old one; reuse of an already-invalidated refresh token
  is treated as theft and can revoke the whole token family).
- **Service-account auth:** a single opaque, DB-checked API key per account
  (not a JWT — needs instant revocability, since reads aren't approval-gated).
  Scope (`read` / `read_write`) lives on the service account, not the key —
  keys exist purely for rotation, not for granting different permission
  levels. One key per account for now; splitting into a dedicated `api_keys`
  table (for zero-downtime rotation / per-key audit) is a safe, low-risk
  addition later if ever needed — not built until actually needed.

## 4. Schema

All primary keys are **client-generated UUIDs** (or UUIDv7/ULID), never
server auto-increment — a record created offline needs a permanent ID the
instant it's created, with no temp-ID/real-ID remapping step once synced.
This also solves multi-device creation collisions for free (each device
picks its own globally-unique ID, no coordination needed). It does NOT solve
concurrent-edit conflicts on the same record — see `updated_at` below.

Naming convention: **"account"** is reserved for auth identities (`users`,
`service_accounts`); **"institution"** is the bank/card/savings/etc. holding.
Don't reuse "account" for the latter anywhere.

### `users`
- `id` (UUID, PK)
- `username`
- `password_hash`
- `role` (`user` | `admin`)
- `active` (bool — deactivation flag; login blocked when false, data intact)
- `created_at`

### `institutions`
- `id` (UUID, PK)
- `owner_user_id` (FK → users)
- `type` (free text — Bank/Card/Savings/Gold/whatever; no fixed lookup table)
- `name`
- `initial_balance` (balance before tracking started in-app)
- `archived` (bool)
- `sync_status` (`synced` | `pending_create` | `pending_update` | `pending_delete`)
- `created_by_service_account_id` (nullable FK → service_accounts; null =
  created directly by the owning user)
- `created_at`

### `transaction_categories`
- `id` (UUID, PK)
- `owner_user_id` (FK → users — categories are per-user, not shared across
  every user on a multi-user server instance)
- `name`
- `archived` (bool)
- `created_by_service_account_id` (nullable FK → service_accounts)

### `transactions`
- `id` (UUID, PK)
- `owner_user_id` (FK → users — **denormalized** on purpose: transactions are
  queried by user on nearly every API call (sync/search/list/balance), and
  an institution's owner never changes in this design, so there's no real
  drift risk. Set from the institution's owner at write time, not taken as
  independent client input, and validated to match on write.)
- `institution_id` (FK → institutions — source institution)
- `destination_institution_id` (nullable FK → institutions — transfer only)
- `category_id` (nullable FK → transaction_categories — null for
  transfer/no-op)
- `type` (`expense` | `income` | `transfer` | `no-op`)
- `amount`
- `transaction_time` (when it actually happened — user-editable, can be
  backdated; this is NOT the same as `created_at`/`updated_at` below)
- `notes` (free text, can be multi-line)
- `sync_status` (same enum as institutions)
- `created_by_service_account_id` (nullable FK → service_accounts)
- `created_at` (immutable, system-set, when the row was first created)
- `updated_at` (changes on every edit — this is the field used for
  conflict detection: a device pushing an edit includes the version it
  based the edit on; if the server's current version has moved past that,
  the push is rejected/flagged as a conflict rather than silently applied)

### `institution_balance_checkpoint` (client-side local cache, synced mode only)
- `institution_id` (FK → institutions)
- `cached_balance` (server-recomputed, never summed from a partial local
  cache)
- `as_of_sync_cursor` (the `ledger_events.version` this balance is valid as
  of)

Offline balance display = `cached_balance` + sum of this device's own
not-yet-synced pending deltas. On every successful sync, the device
overwrites its checkpoint with the server's freshly recomputed number — it
never tries to derive a new balance by diffing a record's old-vs-new state,
because it may not even have the "old" state cached (e.g. another device
edited a row this device never cached). The balance is always a flat,
authoritative number from the server, never assembled client-side.

### `sync_state` (client-side, one row, per-user scope)
- `last_sync_version` — bookmark of how far this device has caught up in
  `ledger_events`. Same cursor concept as the checkpoint's `as_of_sync_cursor`
  — consolidated to one value, not two separate mechanisms.

### `service_accounts`
- `id` (UUID, PK)
- `owner_user_id` (FK → users — scoped to exactly one user's data, never
  cross-user)
- `name`
- `scope` (`read` | `read_write`)
- `key_hash` (single rotatable key; rotating = overwrite this field)
- `revoked_at` (nullable — kills the whole identity and every key under it,
  without deleting the row, since audit/approval history references it)

### `approvals`
- `id` (UUID, PK)
- `service_account_id` (FK → service_accounts — the owning user is derived
  via `service_accounts.owner_user_id`, no separate direct FK needed)
- `action_type` (`create` | `update` | `delete`)
- `payload` (the proposed change)
- `status` (`pending` | `approved` | `rejected`)
- `reviewed_at`
- `created_at`

No admin override of approvals for now (only the owning user reviews their
own queue) — `reviewed_by_user_id` deliberately omitted; trivial nullable
column to add later if that ever changes.

### `ledger_events` (append-only sync log — NOT a data snapshot table)
- `version` (auto-increment PK — this IS the version number, no separate
  counter needed)
- `user_id` (per-user scoped — each user's ledger has its own independent
  version sequence; a global counter shared across every user on the
  instance would make "what's new since N" meaningless)
- `entity_type` (`transaction` | `institution` | `category`)
- `entity_id`
- `change_type` (`create` | `update` | `delete`)
- `created_at`

One row per individual create/update/delete — fine-grained, no batching
(pushing 100 new transactions = 100 rows, version advances by 100 in one
atomic DB transaction). Deliberately stores **no payload/snapshot** — when a
device asks "what changed since N," the server joins each `create`/`update`
entry against the live table for current state (full-row overwrite, not a
field-level diff — idempotent and order-independent, so a row touched twice
before a device catches up just resolves to its latest state, no replay
logic needed). `delete` entries need no data lookup, just report the id as
gone.

## 5. Row-Level Security

Every per-user table (`transactions`, `institutions`, `transaction_categories`,
`service_accounts`, `approvals`, `ledger_events`) gets RLS enabled with this
pattern:

```sql
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;
CREATE POLICY user_isolation ON transactions
  USING (owner_user_id = current_setting('app.current_user_id')::uuid)
  WITH CHECK (owner_user_id = current_setting('app.current_user_id')::uuid);
```

- `app.current_user_id` is set via `SET LOCAL` at the start of each request's
  DB transaction, from the verified JWT — centralized in one piece of
  middleware, not left to individual endpoint authors to remember.
- Use the **single-argument** `current_setting('app.current_user_id')` form
  (not the `missing_ok=true` variant) — if the context was never set, this
  **raises a hard error** rather than silently returning an empty result
  set. Fail loud, not fail silently-empty: a loud exception gets caught in
  testing immediately, a silently-empty result looks exactly like "you have
  no data" and can hide a real bug in production for a long time.
- `WITH CHECK` additionally blocks a write that claims a different
  `owner_user_id` than the authenticated session, even if the payload was
  tampered with to claim otherwise.
- Admin override of another user's data (if ever added) needs an explicit
  bypass (`BYPASSRLS` or a separate policy) — not built, not needed yet.

## 6. API surface

All endpoints versioned (`/v1/...`) — both the mobile-facing surface and the
service-account-facing surface, consistently (not just one side).

**Auth:** `POST /v1/auth/login`, `POST /v1/auth/refresh`, `POST /v1/auth/logout`

**Sync (mobile client only):**
- `POST /v1/sync/push` — batch of pending local creates/updates/deletes, one
  DB transaction, returns new version + confirmed row states.
- `GET /v1/sync/changes?since={version}` — delta pull since a version.
- `GET /v1/sync/balances` — every institution's current balance in one call.

Institutions and categories ride this same generic sync mechanism (they can
also be created offline) — not separate dedicated CRUD endpoints. One
offline-queue mechanism for every entity type, not reimplemented per type.

**Transactions list/search (mobile; extends beyond the local cache when
online — the cache only holds a recent window):**
- `GET /v1/transactions?limit=&cursor=&q=&institution_id=&category_id=&type=&date_from=&date_to=&amount_min=&amount_max=`
  — cursor/keyset pagination (not offset-based), default limit + hard
  ceiling enforced server-side regardless of what's requested.

**Approvals (mobile client, reviewing):**
- `GET /v1/approvals`, `POST /v1/approvals/{id}/approve`, `POST /v1/approvals/{id}/reject`

**Service-account management (mobile client, on behalf of the owning user):**
- `GET /v1/service-accounts`, `POST /v1/service-accounts` (returns the key
  once), `POST /v1/service-accounts/{id}/rotate-key`, `POST /v1/service-accounts/{id}/revoke`

**Service-account-facing API (API key auth, not JWT):**
- `GET /v1/transactions`, `GET /v1/institutions` — gated by scope.
- `POST /v1/transactions`, `PATCH /v1/transactions/{id}`, `DELETE /v1/transactions/{id}`
  — ALWAYS creates an approval entry rather than applying directly,
  regardless of scope. `read_write` only changes whether the account can
  attempt a write at all, never whether it skips the queue.

**Admin:**
- `POST /v1/admin/users`, `GET /v1/admin/users`
- `POST /v1/admin/users/{id}/deactivate`, `POST /v1/admin/users/{id}/reactivate`
- `DELETE /v1/admin/users/{id}` — only permitted on an already-deactivated
  user (two-step guard rail against an accidental irreversible delete)
- `GET /v1/admin/settings`, `PATCH /v1/admin/settings` (registration on/off)

Admin authenticates through the same `/v1/auth/login` as everyone else —
`role` on `users` gates admin-only routes, no separate login flow.

## 7. Open / deliberately deferred

- Admin's scope is intentionally minimal (the 4 actions above). No admin
  override of approvals.
- No multi-currency, attachments, tags, or recurring transactions — not
  requested, not adding speculatively.
- No automatic TTL-based purge of deactivated users — manual two-button
  flow (deactivate, then separately permanently-delete) instead.
- `api_keys` as a separate table (for rotation overlap / per-key audit) is a
  safe additive migration later if ever needed; not built now.
