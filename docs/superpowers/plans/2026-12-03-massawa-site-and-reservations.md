# Massawa Website and Reservation System Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build Massawa's new bilingual, high-end website with its own reservation system and admin panel, in a new private repo `massawa-restaurant`.

**Architecture:** One Next.js App Router app (TypeScript) on Vercel. Pure, unit-tested booking rules (`src/lib/booking/*`) sit under a thin data layer (Drizzle on Neon Postgres). Guest pages live under `/[locale]` (nl default, en), the staff panel under `/admin` behind server-side sessions. Emails go through Resend, with React Email templates, and Vercel Cron runs reminders and maintenance.

**Tech Stack:** Next.js 16 (App Router), React 19, TypeScript (strict), Tailwind CSS 4, next-intl, Drizzle ORM + `@neondatabase/serverless`, PGlite (tests), zod, Resend + `@react-email/components`, `@date-fns/tz` + date-fns, `@node-rs/argon2`, `@vercel/blob`, `@vercel/analytics`, Vitest, Playwright.

**Spec:** `docs/superpowers/specs/2026-12-03-massawa-site-and-reservations-design.md` (approved v3). The approved visual mockup is the artifact "Massawa Style Directions" v3. Its source HTML is copied into the repo as `docs/design/mockup-v3.html` in Task 1.

## Global Constraints

- Time zone `Europe/Amsterdam` for every rule and display. Store `timestamptz` in UTC. Reservation date and time are stored as `date` + `time` (Amsterdam wall clock).
- No secrets in the repo. Every key is in Vercel env vars, documented in `.env.example`.
- Languages: `nl` (default) and `en`. URLs are `/nl/...` and `/en/...`, and `/` redirects to `/nl`. All guest-facing content and emails exist in both.
- No tables, no capacity limits by default. Optional limits (per-slot guests, per-period guests, approval above N guests) exist and default to off (`null`).
- Party size: integer 1–200 (200 is a sanity cap, not a setting).
- Defaults: slot interval 30 min; 30 days ahead; 120 min notice; same-day off; auto-confirm; requests expire after 48 h; change/cancel until 3 h before; reminder 24 h before; post-visit email off; anonymise after 24 months; daily overview 15:00.
- Current hours to seed: every day Dinner 17:00–23:00, last booking 21:30 (the kitchen closes at 22:00; show it as text on the site).
- Restaurant details to seed: Massawa Restaurant, Amsterdamsestraatweg 54, 3513 AG Utrecht, +31 6 24834382, info@massawa-restaurant.nl.
- Every admin page, server action and admin route handler checks the session on the server. No guest data is reachable without a session or a valid manage token.
- Visual tokens: cream `#fbf4e2`, paper `#fffaf0`, green `#2f4a2a`, deep green `#263d23`, orange `#e88a1a`, ink `#24301f`, muted `#5d6655`, line `#e7dcc2`, gold frame `#d9a75c`. Font: Jost (300/400/500/700/800).
- Out of scope: payments, SMS, phone agent, table plans, waitlist, ordering, multiple restaurants, sending newsletters.
- Commit after every task. Messages use the form `feat: …`, `test: …`, `chore: …`.

## Review Focus

1. **Daylight-saving days** (last Sunday of March and of October): offered times, notice-period cutoffs and reminder send times stay correct in Amsterdam wall-clock time. Owned by Task 3 (time) and Task 5 (availability).
2. **Double submit:** a guest double-clicks "Book" or refreshes after posting. Exactly one reservation and one email result. Owned by Task 6 (idempotency by `clientRequestId`).
3. **Stale manage link:** a link used after the cutoff, after a cancellation, or for a past booking shows a clear message and changes nothing. Owned by Task 6 and Task 13.
4. **Closed while booking:** staff close a time while a guest is on the details step. Creation re-checks and returns `closed` with fresh times. Owned by Task 6.
5. **Same guest, different spelling:** `Anna@Mail.com ` and `anna@mail.com`, or `06 12345678` and `+31612345678`, map to one guest profile. Owned by Task 6 (normalisation).

---

## File Structure

```
src/
  app/
    [locale]/(site)/layout.tsx              site shell: frame, nav, footer
    [locale]/(site)/page.tsx                home
    [locale]/(site)/menu/page.tsx
    [locale]/(site)/about/page.tsx
    [locale]/(site)/gallery/page.tsx
    [locale]/(site)/visit/page.tsx          hours, map link, contact form
    [locale]/(site)/reserve/page.tsx        booking flow
    [locale]/(site)/booking/[token]/page.tsx manage my booking
    [locale]/(site)/privacy/page.tsx
    admin/login/page.tsx, admin/reset/page.tsx, admin/invite/[token]/page.tsx
    admin/(panel)/layout.tsx                guard + admin shell
    admin/(panel)/page.tsx                  today view
    admin/(panel)/reservations/...          list, [id], new
    admin/(panel)/guests/...                list, [id]
    admin/(panel)/settings/page.tsx, closures/page.tsx
    admin/(panel)/menu/page.tsx, content/page.tsx, gallery/page.tsx
    admin/(panel)/emails/page.tsx, reports/page.tsx, staff/page.tsx, activity/page.tsx
    api/availability/route.ts
    api/cron/[job]/route.ts
    api/admin/export/[kind]/route.ts        CSV
    sitemap.ts, robots.ts
  lib/
    db/schema.ts, db/client.ts, db/test-db.ts
    time.ts
    booking/settings.ts, booking/availability.ts, booking/load.ts,
    booking/reservations.ts, booking/tokens.ts
    guests.ts, audit.ts, rate-limit.ts, reports.ts, csv.ts
    auth/password.ts, auth/session.ts, auth/guard.ts, auth/staff.ts
    email/send.ts, email/ics.ts, email/texts.ts, email/templates/*.tsx
    jobs.ts                                  cron job bodies
    content/menu.ts, content/pages.ts, content/gallery.ts
  components/site/*   Frame, Nav, Footer, Tag, Button, Plate, DishCard, BookingBar, HoursBand
  components/admin/*  Shell, StatusButtons, Timeline, forms
  i18n/routing.ts, i18n/request.ts, messages/nl.json, messages/en.json
  middleware.ts
scripts/seed.ts, scripts/import-supabase.ts
drizzle/ (generated migrations)
tests/unit/*, tests/e2e/*
```

---

### Task 1: Project scaffold, tooling and design tokens

**Files:**
- Create: the Next.js app (`create-next-app` with TS, Tailwind, App Router, `src/`), `src/app/globals.css`, `docs/design/mockup-v3.html`, `.env.example`, `vitest.config.ts`, `playwright.config.ts`, `.github/workflows/ci.yml`, `README.md`
- Test: `tests/unit/smoke.test.ts`

**Interfaces:**
- Produces: npm scripts `dev`, `build`, `lint`, `typecheck` (`tsc --noEmit`), `test` (vitest run), `e2e` (playwright), `db:generate`, `db:migrate`, `db:seed`. Tailwind theme colours `cream, paper, green, green-deep, orange, ink, muted, line, gold`, font `font-sans` = Jost via `next/font/google`.

- [ ] **Step 1:** Scaffold with `npx create-next-app@latest massawa-restaurant --ts --tailwind --app --src-dir --eslint --use-npm`, then install the Tech Stack packages. Pin exact versions in `package.json`. No `"latest"`. Do **not** set `typescript.ignoreBuildErrors`.
- [ ] **Step 2:** Copy the approved mockup HTML into `docs/design/mockup-v3.html`, and its images into `public/images/` (`platter.jpg`, `room.jpg`, `kitfo.jpg`, `doro.jpg`, `samosa.jpg`).
- [ ] **Step 3:** Put the colour tokens from Global Constraints in `globals.css` as `@theme` variables.
- [ ] **Step 4:** Write `.env.example` with `DATABASE_URL`, `RESEND_API_KEY`, `EMAIL_FROM`, `SITE_URL`, `CRON_SECRET`, `BLOB_READ_WRITE_TOKEN`, `SESSION_SECRET`, `SUPABASE_IMPORT_URL`, `SUPABASE_IMPORT_KEY`, each with a one-line comment.
- [ ] **Step 5:** Write `tests/unit/smoke.test.ts` asserting `1 + 1 === 2`. Run `npm test`. Expected: 1 passed.
- [ ] **Step 6:** Add a CI workflow running `npm ci`, `lint`, `typecheck` and `test` on push and PR. In `README.md`, note that Vercel previews per PR use a Neon branch database through the Vercel–Neon integration (set up at launch, `docs/LAUNCH.md`).
- [ ] **Step 7:** Run `npm run build`. Expected: success. Commit `chore: scaffold project`.

### Task 2: Database schema and test database

**Files:**
- Create: `src/lib/db/schema.ts`, `src/lib/db/client.ts`, `src/lib/db/test-db.ts`, `drizzle.config.ts`
- Test: `tests/unit/schema.test.ts`

**Interfaces:**
- Produces:
  - `db` (Drizzle over Neon serverless) and `type DB` from `client.ts`.
  - `createTestDb(): Promise<DB>`: a PGlite instance with migrations applied, used by every DB test.
  - `withTx<T>(db, fn:(tx)=>Promise<T>)`.
  - Tables:
    - `settings` (id=1, `data jsonb`)
    - `service_periods` (id, weekday 1–7 ISO, name_nl, name_en, opens, closes, last_booking `time`, enabled)
    - `closures` (id, kind `'closed'|'special_hours'`, start_date, end_date, period_id null, time null, opens/closes/last_booking null, reason_nl, reason_en, created_by)
    - `guests` (id, first_name, last_name, email_norm unique null, phone_norm null, email, phone, notes, allergies, tags text[], newsletter bool, consent_at, anonymised_at, created_at)
    - `reservations` (id uuid, date, time, party_size, status enum, source enum `website|phone|walk_in|staff`, locale, guest_id, guest_note, staff_note, manage_token unique, client_request_id unique null, reminder_sent_at, post_visit_sent_at, request_expires_at, created_at, updated_at)
    - `reservation_events` (id, reservation_id, at, actor_staff_id null, actor_kind `guest|staff|system`, type, data jsonb)
    - `email_templates` (key, locale, subject, intro; pk key+locale)
    - `email_log` (id, reservation_id null, to, template_key, status `sent|failed`, error, provider_id, at)
    - `menu_categories` (id, sort, name_nl, name_en, visible)
    - `menu_items` (id, category_id, sort, name, name_local null, desc_nl, desc_en, price_cents, tags text[], image_url, visible)
    - `content_blocks` (key, locale, body jsonb; pk key+locale)
    - `gallery_images` (id, url, alt_nl, alt_en, sort)
    - `staff_users` (id, email unique, name, role `owner|staff`, password_hash null, active, created_at)
    - `sessions` (id = sha256 of token, staff_id, expires_at)
    - `auth_tokens` (id, staff_id, kind `reset|invite`, token_hash, expires_at, used_at)
    - `audit_log` (id, staff_id, action, entity, entity_id, data jsonb, at)
    - `rate_limits` (key, window_start, count; pk key+window_start)
    - `date_locks` (date pk)
  - Indexes: `reservations(date, time)`, `reservations(status)`, `guests(phone_norm)`.

- [ ] **Step 1: Write the failing test** `tests/unit/schema.test.ts`: `createTestDb()`, insert a guest and a reservation, read the reservation back with `status === 'confirmed'`. Inserting a second reservation with the same `client_request_id` throws.
- [ ] **Step 2:** Run `npm test -- schema`. Expected: FAIL (module not found).
- [ ] **Step 3:** Implement the schema and clients. Run `npm run db:generate` to create the first migration in `drizzle/`. `createTestDb` applies `drizzle/` migrations with `drizzle-orm/pglite/migrator`.
- [ ] **Step 4:** Run `npm test -- schema`. Expected: PASS.
- [ ] **Step 5:** Commit `feat: database schema`.

### Task 3: Amsterdam time helpers

**Files:**
- Create: `src/lib/time.ts`
- Test: `tests/unit/time.test.ts`

**Interfaces:**
- Produces:
  - `TZ = 'Europe/Amsterdam'`
  - `toInstant(date: string, time: string): Date` (Amsterdam wall clock → UTC instant)
  - `amsDate(d: Date): string` (`YYYY-MM-DD`)
  - `amsTime(d: Date): string` (`HH:mm`)
  - `addDays(date: string, n: number): string`
  - `isoWeekday(date: string): 1|2|3|4|5|6|7`
  - `minutes(time: string): number`
  - `fromMinutes(m: number): string`

- [ ] **Step 1: Write failing tests:**
  - `toInstant('2026-07-01','19:00').toISOString() === '2026-07-01T17:00:00.000Z'` (summer, +2)
  - `toInstant('2026-01-15','19:00').toISOString() === '2026-01-15T18:00:00.000Z'` (winter, +1)
  - `toInstant('2026-03-29','19:00').toISOString() === '2026-03-29T17:00:00.000Z'` (DST start day)
  - `toInstant('2026-10-25','19:00').toISOString() === '2026-10-25T18:00:00.000Z'` (DST end day)
  - `amsDate(new Date('2026-12-31T23:30:00Z')) === '2027-01-01'`
  - `isoWeekday('2026-12-07') === 1`
  - `addDays('2026-03-28', 1) === '2026-03-29'`
  - `fromMinutes(minutes('21:30')) === '21:30'`
- [ ] **Step 2:** Run `npm test -- time`. Expected: FAIL.
- [ ] **Step 3:** Implement with `@date-fns/tz` (`TZDate`). Never use `toISOString()` to derive a local date.
- [ ] **Step 4:** Run `npm test -- time`. Expected: PASS. Commit `feat: amsterdam time helpers`.

### Task 4: Settings

**Files:**
- Create: `src/lib/booking/settings.ts`
- Test: `tests/unit/settings.test.ts`

**Interfaces:**
- Consumes: `DB`, `settings` table.
- Produces:
  ```ts
  type Settings = {
    slotIntervalMin: 15 | 30; daysAhead: number; minNoticeMin: number; sameDayAllowed: boolean;
    confirmationMode: 'auto' | 'approval';
    limits: { perSlotGuests: number | null; perPeriodGuests: number | null; approvalAbove: number | null };
    changeCutoffHours: number; requestExpiryHours: number;
    email: { senderName: string; replyTo: string; staffRecipients: string[]; reminderHoursBefore: number;
             postVisitEnabled: boolean; dailyOverviewTime: string };
    restaurant: { name: string; street: string; postcode: string; city: string; phone: string; email: string;
                  instagram?: string; facebook?: string };
    retentionMonths: number;
  }
  ```
  - `DEFAULT_SETTINGS: Settings` (values from Global Constraints; `senderName 'Massawa Restaurant'`, `replyTo` and `staffRecipients` = the info@ address)
  - `settingsSchema` (zod)
  - `getSettings(db): Promise<Settings>`: merges the stored data over the defaults, so new fields get defaults
  - `updateSettings(db, patch: DeepPartial<Settings>, staffId: string): Promise<Settings>`: validates, saves, writes an `audit_log` row

- [ ] **Step 1: Write failing tests:**
  - an empty table returns `DEFAULT_SETTINGS`
  - `updateSettings(db,{limits:{perSlotGuests:20}},id)` keeps `approvalAbove === null`
  - `updateSettings(db,{slotIntervalMin:20 as any},id)` rejects
  - an audit row exists after an update
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: settings`.

### Task 5: Availability engine (pure)

**Files:**
- Create: `src/lib/booking/availability.ts`, `src/lib/booking/load.ts`
- Test: `tests/unit/availability.test.ts`, `tests/unit/load.test.ts`

**Interfaces:**
- Consumes: `Settings`, time helpers.
- Produces:
  ```ts
  type Period = { id: number; weekday: number; opens: string; closes: string; lastBooking: string; enabled: boolean };
  type Closure = { kind: 'closed' | 'special_hours'; startDate: string; endDate: string; periodId: number | null;
                   time: string | null; opens?: string; closes?: string; lastBooking?: string };
  type Load = { periodId: number; time: string; partySize: number }; // holding statuses only
  type DayInput = { date: string; now: Date; settings: Settings; periods: Period[]; closures: Closure[]; load: Load[] };
  type Reason = 'closed' | 'outside_hours' | 'too_soon' | 'too_far' | 'same_day_off' | 'past'
              | 'limit_slot' | 'limit_period' | 'invalid_party';
  function slotsForDay(input: Omit<DayInput,'load'|'now'>): { time: string; periodId: number }[];
  function checkTime(input: DayInput & { time: string; partySize: number; ignoreLimits?: boolean })
    : { ok: true; mode: 'confirm' | 'request'; periodId: number } | { ok: false; reason: Reason };
  function availableTimes(input: DayInput & { partySize: number }): string[];
  function dayStatus(input: DayInput): 'open' | 'closed'; // for the date picker
  // load.ts
  function loadDay(db: DB, date: string): Promise<Omit<DayInput,'now'|'settings'|'date'>>;
  ```
- Rules:
  - Slots start at `opens` and repeat every `slotIntervalMin` up to and including `lastBooking`.
  - A `special_hours` closure replaces that day's hours.
  - A `closed` closure removes the whole day, one period (`periodId`) or one `time`.
  - Too soon: the instant is before `now + minNoticeMin`, or the date is today and `sameDayAllowed` is false (`same_day_off`).
  - `too_far`: the date is after `today + daysAhead`.
  - Limits apply only when not `null` and `ignoreLimits` isn't set.
  - `mode` is `'request'` when `confirmationMode === 'approval'` or `partySize > limits.approvalAbove`.
  - Holding statuses for `load`: `requested`, `confirmed`, `arrived`, `seated`.

- [ ] **Step 1: Write failing tests** (base: `now = toInstant('2026-12-10','12:00')`, the seeded Dinner period on every weekday, default settings):
  - `availableTimes` for `2026-12-11`, party 2 equals `['17:00','17:30',…,'21:30']` (10 slots)
  - same date with `slotIntervalMin:15` → 19 slots, last `'21:30'`
  - `2026-12-10` (today) → `[]`; `checkTime` reason `same_day_off`
  - `sameDayAllowed:true`, `now` 16:00 on 2026-12-10, `minNoticeMin:120` → first time `'18:00'`
  - `2027-01-10` (31 days ahead) → `too_far`; `2027-01-09` → ok
  - a closed day → `[]` and `dayStatus === 'closed'`; a closed time `'19:00'` → that time missing, others present
  - special hours `18:00–22:00` with last booking `20:30` → `'18:00'…'20:30'`
  - `perSlotGuests:20` with load 18 at 19:00: party 2 ok, party 3 `limit_slot`; `ignoreLimits:true` → ok
  - `perPeriodGuests:50` with load 49: party 2 `limit_period`
  - `approvalAbove:10`: party 11 → `mode:'request'`; party 10 → `'confirm'`
  - party 0, 201 or 2.5 → `invalid_party`
  - DST: for `2026-03-29` and `2026-10-25`, `availableTimes` still starts at `'17:00'` and has 10 slots
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement the pure functions, then `loadDay` (one query each for periods, closures overlapping the date, and holding reservations on the date). Add a `load.test.ts` case on PGlite: a cancelled reservation is not in `load`.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: availability engine`.

### Task 6: Guests and reservation service

**Files:**
- Create: `src/lib/guests.ts`, `src/lib/booking/tokens.ts`, `src/lib/booking/reservations.ts`, `src/lib/audit.ts`
- Test: `tests/unit/guests.test.ts`, `tests/unit/reservations.test.ts`

**Interfaces:**
- Consumes: `checkTime`, `loadDay`, `getSettings`, `toInstant`.
- Produces:
  ```ts
  // guests.ts
  normaliseEmail(s: string): string                // trim + lowercase
  normalisePhone(s: string): string                // E.164, default region NL ('06 12345678' -> '+31612345678')
  upsertGuest(tx, g: { firstName; lastName; email; phone; newsletter: boolean; consent: true }): Promise<string> // by email_norm, else phone_norm
  mergeGuests(db, keepId: string, dropId: string, staffId: string): Promise<void>
  exportGuest(db, id): Promise<object>             // profile + reservations as JSON
  anonymiseGuest(db, id, staffId | 'system'): Promise<void>
  // tokens.ts
  newToken(): string                               // 32 random bytes, base64url
  // reservations.ts
  type Actor = { kind: 'guest' } | { kind: 'staff'; staffId: string } | { kind: 'system' };
  type CreateInput = { date; time; partySize: number; firstName; lastName; email: string; phone: string;
    guestNote?: string; newsletter: boolean; consent: true; locale: 'nl' | 'en';
    source: 'website' | 'phone' | 'walk_in' | 'staff'; clientRequestId?: string };
  createReservation(db, input: CreateInput, ctx: { actor: Actor; now: Date; override?: boolean; notify?: boolean })
    : Promise<{ ok: true; reservation: Reservation; duplicate: boolean } | { ok: false; reason: Reason; times: string[] }>;
  changeReservation(db, id, patch: { date?; time?; partySize? }, ctx): Promise<same union>;
  cancelReservation(db, id, by: 'guest' | 'restaurant', ctx): Promise<{ ok: true } | { ok: false; reason: 'cutoff' | 'not_active' }>;
  setStatus(db, id, status: Status, ctx): Promise<void>;   // approve = requested→confirmed, decline = requested→declined
  findByToken(db, token): Promise<Reservation | null>;
  guestCanChange(r: Reservation, now: Date, s: Settings): boolean; // active status, now < start - changeCutoffHours
  expireRequests(db, now): Promise<number>;
  ```
- Rules:
  - Create and change run in one transaction. When any limit is on and there's no `override`, take `SELECT … FOR UPDATE` on `date_locks(date)` (insert if missing) before `loadDay` and `checkTime`.
  - A known `clientRequestId` returns the existing reservation with `duplicate: true` and sends no email.
  - `mode: 'request'` sets status `requested` and `request_expires_at = min(now + requestExpiryHours, start − 24h)`.
  - Every change writes a `reservation_events` row.
  - Allowed status moves:
    - `requested` → `confirmed` | `declined` | `cancelled_*`
    - `confirmed` → `arrived` | `seated` | `no_show` | `cancelled_*`
    - `arrived` → `seated` | `completed`
    - `seated` → `completed`
    - Anything else throws `InvalidTransition`.
  - Emails are sent after commit through `notify` (Task 8); an email failure never rolls back a booking.

- [ ] **Step 1: Write failing tests:**
  - `normalisePhone('06 12345678') === '+31612345678'` and `normalisePhone('+31 6 1234 5678') === '+31612345678'`; `normaliseEmail(' Anna@Mail.com ') === 'anna@mail.com'`
  - two bookings with `Anna@Mail.com` and `anna@mail.com` → one guest row
  - create with valid input → `status 'confirmed'`, a 43-char `manage_token`, one `created` event
  - the same `clientRequestId` twice → the second has `duplicate: true` and the reservation count is 1
  - create at a time closed after the guest loaded times → `{ok:false, reason:'closed'}` with `times` excluding it
  - `perSlotGuests:4`, two concurrent `createReservation` calls for 3 guests at 19:00 (`Promise.all`) → exactly one ok, one `limit_slot`
  - `approvalAbove:10` with party 12 → `requested` and `request_expires_at` set; `expireRequests(now + 49h)` → `declined` and returns 1
  - `cancelReservation` by guest 2 h before start → `cutoff`; 4 h before → ok, status `cancelled_by_guest`; a second cancel → `not_active`
  - `changeReservation` on a cancelled booking → `{ok:false}`; changing time to an open slot → ok, plus a `changed` event
  - `setStatus(completed → seated)` throws `InvalidTransition`
  - `anonymiseGuest` clears name, email and phone, and keeps reservations with their party size
  - `mergeGuests` moves reservations to `keepId` and deletes `dropId`
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. `audit.ts` exports `audit(tx, staffId, action, entity, entityId, data)`.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: reservation service`.

### Task 7: Staff authentication

**Files:**
- Create: `src/lib/auth/password.ts`, `src/lib/auth/session.ts`, `src/lib/auth/guard.ts`, `src/lib/auth/staff.ts`, `src/app/admin/login/page.tsx`, `src/app/admin/reset/page.tsx`, `src/app/admin/invite/[token]/page.tsx`, `src/middleware.ts`
- Test: `tests/unit/auth.test.ts`

**Interfaces:**
- Produces:
  - `hashPassword(p): Promise<string>`, `verifyPassword(hash, p): Promise<boolean>` (argon2id)
  - `createSession(db, staffId): Promise<string>`: the raw token goes in the `massawa_session` cookie (httpOnly, secure, sameSite lax, 30 days); the DB stores sha256
  - `getSession(db, token): Promise<{ staff: Staff } | null>` (rejects expired sessions and inactive staff)
  - `destroySession`
  - `requireStaff(role?: 'owner'): Promise<Staff>` for pages and actions: redirects to `/admin/login` with no session, throws 403 on the wrong role
  - `login(db, email, password): Promise<string | null>`: rate-limited, 5 tries per 15 min per email+IP
  - `startReset(db, email)`: always resolves, emails a 1-hour token only if the account exists
  - `finishReset`, `inviteStaff(db, email, name, role, ownerId)` (7-day token), `acceptInvite`, `deactivateStaff`
  - Password rule: at least 10 characters.
  - `scripts/seed.ts` creates the first owner from the `SEED_OWNER_EMAIL` env var and prints a one-time invite link.

- [ ] **Step 1: Write failing tests:**
  - a hash verifies the right password and rejects a wrong one
  - `login` with a wrong password 6 times → the 6th returns null even with the correct password
  - `getSession` for a deactivated staff member → null
  - an expired session → null
  - a reset token can be used once only
  - an invite token expires after 7 days
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. `middleware.ts` only does the locale routing (Task 10) and a cheap cookie-presence redirect for `/admin/*`; the real check is `requireStaff` in `admin/(panel)/layout.tsx` and in every server action. Build the login page in the admin style (Task 14).
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: staff auth`.

### Task 8: Emails

**Files:**
- Create: `src/lib/email/send.ts`, `src/lib/email/ics.ts`, `src/lib/email/texts.ts`, `src/lib/email/templates/{Layout,Reservation,StaffNotice,DailyOverview,Contact,Auth}.tsx`
- Test: `tests/unit/email.test.ts`

**Interfaces:**
- Produces:
  - `type EmailKey = 'confirmed'|'request_received'|'request_approved'|'request_declined'|'changed'|'cancelled'|'reminder'|'post_visit'|'staff_new'|'staff_request'|'staff_cancelled'|'daily_overview'|'contact'|'reset'|'invite'`
  - `DEFAULT_TEXTS: Record<EmailKey, Record<'nl'|'en', { subject: string; intro: string }>>`. Subjects may use `{name}`, `{date}`, `{time}`, `{guests}`.
  - `getTexts(db, key, locale)`: the DB override, else the default
  - `sendEmail(db, { key, to, locale, data, reservationId?, attachments? }): Promise<{ ok: boolean }>`: renders the template, sends through Resend, writes `email_log`, never throws
  - `notifyReservation(db, reservationId, event: 'created'|'approved'|'declined'|'changed'|'cancelled')`: picks the guest email and the staff email
  - `resendLogged(db, logId)`
  - When `EMAIL_TRANSPORT=memory` (tests and local dev), `sendEmail` skips Resend and logs the email as `sent` with `provider_id 'memory'`.
  - `buildIcs(r, restaurant): string`: VEVENT with Amsterdam `TZID` and `DTSTART`, 2-hour duration
  - Guest emails show the date in the guest's language, the party size, the address and phone, and a "Manage my booking" button linking to `${SITE_URL}/${locale}/booking/${token}`.
  - The layout follows the site style: cream background, green header with "MASSAWA", orange buttons.

- [ ] **Step 1: Write failing tests** (Resend mocked with `vi.mock('resend')`):
  - `sendEmail` with a mocked success writes an `email_log` row `status 'sent'`
  - a mocked throw → `status 'failed'`, returns `{ok:false}`, doesn't throw
  - `notifyReservation(created)` for an nl booking sends a guest subject in Dutch plus a staff email to every `staffRecipients` address
  - `buildIcs` contains `DTSTART;TZID=Europe/Amsterdam:20261211T193000`
  - a DB override for `confirmed`/`en` replaces the default subject
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. Wire `notify` in `reservations.ts` to call `notifyReservation` after commit when `notify !== false`.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: emails`.

### Task 9: Scheduled jobs

**Files:**
- Create: `src/lib/jobs.ts`, `src/app/api/cron/[job]/route.ts`, `vercel.json`
- Test: `tests/unit/jobs.test.ts`

**Interfaces:**
- Produces:
  - `sendReminders(db, now)`: `confirmed` bookings starting within `reminderHoursBefore` with `reminder_sent_at` null; sets `reminder_sent_at`; returns the count
  - `sendDailyOverview(db, now)`: runs when the Amsterdam time is ≥ `dailyOverviewTime` and today's overview isn't logged yet; lists tonight's holding bookings
  - `sendPostVisit(db, now)`: when enabled, sends to `completed` bookings from yesterday
  - `runRetention(db, now)`: anonymises guests whose last reservation is older than `retentionMonths`
  - `expireRequests`
  - The route accepts `GET` with `Authorization: Bearer ${CRON_SECRET}` (otherwise 401). `job ∈ {hourly, nightly}`: hourly runs reminders, the daily overview and request expiry; nightly runs post-visit and retention.
  - `vercel.json` crons: `/api/cron/hourly` at `5 * * * *`, `/api/cron/nightly` at `30 3 * * *`.

- [ ] **Step 1: Write failing tests:**
  - a booking at 19:00 tomorrow, `now` today 19:30 → one reminder; running again → 0
  - a cancelled booking gets no reminder
  - the daily overview isn't sent at 14:59, is sent once at 15:05, and not again at 16:05
  - retention anonymises a guest last seen 25 months ago and keeps one seen 23 months ago
  - the route without the bearer → 401
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: scheduled jobs`.

### Task 10: i18n and site shell

**Files:**
- Create: `src/i18n/routing.ts`, `src/i18n/request.ts`, `messages/nl.json`, `messages/en.json`, `src/app/[locale]/(site)/layout.tsx`, `src/components/site/{Frame,Nav,Footer,Tag,Button,LangSwitch}.tsx`
- Modify: `src/middleware.ts`
- Test: `tests/e2e/shell.spec.ts`

**Interfaces:**
- Produces:
  - `routing` (`locales ['nl','en']`, `defaultLocale 'nl'`, `localePrefix 'always'`)
  - `<Tag>` (outlined label with four corner dots)
  - `<Button variant="solid|outline">` (offset shadow: orange behind solid, `#e7c88f` behind outline)
  - `<Frame>` (paper background, 1.5px gold border, radius 22px, max-width 1320px)
  - `<Nav>`: logo mark + "MASSAWA"; links Home, Menu, About, Gallery, Visit, Reserve; phone in orange; language switch; collapses to a menu button below 800px
  - `<Footer>`: deep green; address, phone, email, hours from settings
  - `<html lang>` follows the locale
  - `<Analytics />` from `@vercel/analytics/react` in the root layout (cookieless)

- [ ] **Step 1: Write a failing e2e test:** `/` redirects to `/nl`; `/en` shows "Reserve" in the nav and `/nl` shows "Reserveren"; at 390px there's no horizontal scroll (`scrollWidth === 390`).
- [ ] **Step 2:** Run `npm run e2e -- shell --trace off`. Expected: FAIL.
- [ ] **Step 3:** Implement to match `docs/design/mockup-v3.html`.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: site shell and i18n`.

### Task 11: Content model, menu and public pages

**Files:**
- Create: `src/lib/content/{menu,pages,gallery}.ts`, `scripts/seed.ts` (extend), `scripts/seed-data/menu.ts`, the pages `page.tsx` (home), `menu`, `about`, `gallery`, `visit`, `privacy`, `src/components/site/{Plate,DishCard,HoursBand,Collage,CtaBlock,BookingBar}.tsx`, `src/app/sitemap.ts`, `src/app/robots.ts`
- Test: `tests/unit/content.test.ts`, `tests/e2e/pages.spec.ts`

**Interfaces:**
- Consumes: `getSettings`, the periods table (hours shown everywhere come from settings and periods).
- Produces:
  - `getMenu(db, locale)` → visible categories with visible items, sorted; prices formatted `€23,00` (nl) / `€23.00` (en)
  - `getBlock(db, key, locale)`, `setBlock(db, key, locale, body, staffId)` for keys `home.hero`, `home.story`, `about.body`, `privacy.body`
  - `getGallery(db)`
  - `formatHours(periods, closures, locale)`
  - `submitContact(formData)`: server action; zod-validated; honeypot field `website` must be empty; rate-limited 5/hour/IP; emails `contact` to `staffRecipients`
- Seed: all 79 menu items and 14 categories copied from the old repo's `components/menu.tsx`, with prices in cents, Amharic names in `name_local`, `desc_en` from the old text and `desc_nl` translated by the implementer. Flag the translations in the PR description for the owner to check.
- Home follows the mockup, with these sections in order: hero (plate + "75+" badge computed from the item count rounded down to 5, "Daily fresh injera" stamp), booking bar, story with collage, hours band, signature dishes (3 items tagged `signature`), CTA block.
- The page includes `Restaurant` JSON-LD with `openingHoursSpecification` from the periods, and the Google verification meta `RVRrR7vz4FFR1eJvkHJbcfJdHwgKUNHR9eWpbGW8JcU`.

- [ ] **Step 1: Write failing tests:**
  - `getMenu(db,'nl')` hides an item with `visible=false`
  - the price formats as `€23,00` for nl
  - `formatHours` for the seed → nl `"Maandag t/m zondag 17:00 – 23:00"`
  - contact with the honeypot filled → resolves without sending
  - e2e: the home page has an h1, 3 dish cards and a booking bar; the menu page lists "Massawa Special Kitfo" with "€23,00" on `/nl/menu`
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. Use `next/image` for photos.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: public pages and menu`.

### Task 12: Availability API and rate limiting

**Files:**
- Create: `src/lib/rate-limit.ts`, `src/app/api/availability/route.ts`
- Test: `tests/unit/rate-limit.test.ts`, `tests/unit/availability-route.test.ts`

**Interfaces:**
- Produces:
  - `rateLimit(db, key: string, limit: number, windowSec: number): Promise<boolean>` (true = allowed; fixed window in the `rate_limits` table)
  - `GET /api/availability?date=YYYY-MM-DD&party=N` → `{ times: string[], mode: 'confirm'|'request', closedReason?: {nl,en} }`
  - `GET /api/availability?month=YYYY-MM` → `{ days: Record<date, 'open'|'closed'> }`
  - Limit: 60 requests/min/IP; over it → 429. Bad params → 400.

- [ ] **Step 1: Write failing tests:**
  - the 61st call in a window → false
  - the route with `party=0` → 400
  - a valid request for tomorrow → 200 with 10 times
  - month mode marks a seeded closure date `closed`
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: availability api`.

### Task 13: Booking flow and manage-my-booking

**Files:**
- Create: `src/app/[locale]/(site)/reserve/page.tsx`, `reserve/actions.ts`, `reserve/BookingFlow.tsx`, `src/app/[locale]/(site)/booking/[token]/page.tsx`, `booking/[token]/actions.ts`
- Test: `tests/e2e/booking.spec.ts`

**Interfaces:**
- Consumes: `createReservation`, `changeReservation`, `cancelReservation`, `findByToken`, `guestCanChange`, `/api/availability`, `rateLimit`.
- Produces:
  - `bookAction(formData)`: zod validation (names 1–60 chars, valid email, phone normalisable, party 1–200, consent must be `on`, note ≤ 500); honeypot `website`; rate limit 10/hour/IP; `clientRequestId` generated once per flow in the client. Returns `{ok, token, mode}` or a field-error map.
  - Steps:
    1. Party size (number input with −/+ and quick picks 1–8), a calendar with closed days disabled, and time buttons loaded live.
    2. Details form.
    3. Confirmation screen (different copy for `request`).
  - The booking bar on Home deep-links to `/reserve?party=&date=&time=`.
  - Manage page:
    - shows the booking
    - if `guestCanChange` is true: a change form (same pickers) and a cancel button with confirmation
    - otherwise it explains why (`past`, `cancelled`, `cutoff` → "call +31 6 24834382") and shows no forms
    - an unknown token → 404 page

- [ ] **Step 1: Write failing e2e tests** (test DB seeded; `EMAIL_TRANSPORT=memory` makes `sendEmail` record to `email_log` without Resend):
  - book 2 guests tomorrow 19:00 → the confirmation screen shows the date and time, and `email_log` has `confirmed` + `staff_new`
  - double-clicking "Book" → one reservation
  - open the manage link, change to 20:00 → `changed` is logged
  - cancel → the status shows cancelled, and the cancel button is gone on reload
  - a manage link for a booking 1 hour away → no forms, shows the phone number
  - submitting without consent → a field error, nothing created
- [ ] **Step 2:** Run `npm run e2e -- booking --trace off`. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: booking flow`.

### Task 14: Admin shell and today view

**Files:**
- Create: `src/lib/booking/closures.ts`, `src/app/admin/(panel)/layout.tsx`, `src/app/admin/(panel)/page.tsx`, `src/components/admin/{Shell,StatusButtons,Timeline,DayPicker,QuickAdd}.tsx`, `src/app/admin/(panel)/actions.ts`
- Test: `tests/e2e/admin-today.spec.ts`

**Interfaces:**
- Consumes: `requireStaff`, `loadDay`, `setStatus`, `createReservation` (source `walk_in`/`phone`, `actor` staff, `notify` switch).
- Produces:
  - Shell: a sidebar on ≥1024px and a bottom tab bar on phones; items are filtered by role; the calmer admin style (paper ground, green, Jost).
  - Today view `?date=`:
    - counters (bookings, guests expected, arrived/seated, no-shows)
    - a list grouped by time: name, party, tags, notes, status buttons
    - a timeline bar chart of guests per slot (HTML rows, % widths)
    - a "Close this time" action per slot (owner and staff)
    - quick-add walk-in or phone booking
  - `closeTime(db, { date, time: string | null, periodId: number | null, reasonNl, reasonEn }, staffId)` in `src/lib/booking/closures.ts` inserts a `closed` closure and writes an audit row. Task 16 reuses it.

- [ ] **Step 1: Write failing e2e tests:**
  - not logged in, `/admin` → `/admin/login`
  - staff logs in and sees today's seeded bookings
  - clicking "Arrived" → status updated, a `status` event written
  - adding a walk-in for 4 → appears in the list
  - staff sees no "Settings" link
  - at 390px the list has no horizontal scroll
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: admin today view`.

### Task 15: Admin reservations

**Files:**
- Create: `src/app/admin/(panel)/reservations/page.tsx`, `reservations/[id]/page.tsx`, `reservations/new/page.tsx`, `reservations/actions.ts`
- Test: `tests/e2e/admin-reservations.spec.ts`

**Interfaces:**
- Produces:
  - List: search (name/email/phone) and filters (date range, status, source), 50 per page.
  - Detail: guest, history from `reservation_events`, staff note editing, status actions (approve/decline for `requested`), change date/time/party (with an override checkbox when a limit fails), cancel by the restaurant with an "email the guest" switch, and a resend button for failed emails from `email_log`.
  - New: the same form as staff quick-add with every field.

- [ ] **Step 1: Write failing e2e tests:**
  - search "anna" finds Anna's booking
  - approving a `requested` booking → `confirmed` and a `request_approved` email logged
  - creating a booking on a closed date without override → error; with override → created with a warning badge
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: admin reservations`.

### Task 16: Admin settings and closures

**Files:**
- Create: `src/app/admin/(panel)/settings/page.tsx`, `settings/actions.ts`, `src/app/admin/(panel)/closures/page.tsx`, `closures/actions.ts`
- Test: `tests/e2e/admin-settings.spec.ts`

**Interfaces:**
- Produces (owner only, except `closeTime`):
  - Settings form grouped as Booking rules, Optional limits (each a switch plus a number), Emails, Restaurant details and Privacy, saved through `updateSettings`.
  - Service periods editor per weekday: add/remove a period, opens/closes/last booking, enabled.
  - Closures:
    - a month calendar with three kinds: closed (day/range), special hours, close a period or a single time
    - each with NL/EN reasons
  - Closures page uses `closeTime` from Task 14 plus `addClosure`/`removeClosure` in the same file for the other kinds.

- [ ] **Step 1: Write failing e2e tests:**
  - the owner sets the slot interval to 15 → the public reserve page shows 19 times for tomorrow
  - the owner closes tomorrow → the reserve calendar shows tomorrow disabled
  - staff visiting `/admin/settings` → 403 page
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: admin settings and closures`.

### Task 17: Admin guests

**Files:**
- Create: `src/app/admin/(panel)/guests/page.tsx`, `guests/[id]/page.tsx`, `guests/actions.ts`
- Test: `tests/e2e/admin-guests.spec.ts`

**Interfaces:**
- Consumes: `mergeGuests`, `exportGuest`, `anonymiseGuest`.
- Produces:
  - List with search; columns name, visits (completed), last visit, no-shows, tags.
  - Detail: edit notes, allergies and tags (staff can); booking history; and for the owner only: merge (search another guest), export JSON (download), anonymise (type-to-confirm).

- [ ] **Step 1: Write failing e2e tests:**
  - the detail page shows a visit count of 2 for a guest with 2 completed bookings
  - merging two Annas leaves one with 3 bookings
  - anonymising → the name shows "Anonymised guest"
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: admin guests`.

### Task 18: Admin menu, content, gallery and email texts

**Files:**
- Create: `src/app/admin/(panel)/menu/page.tsx` + `actions.ts`, `content/page.tsx` + `actions.ts`, `gallery/page.tsx` + `actions.ts`, `emails/page.tsx` + `actions.ts`
- Test: `tests/e2e/admin-content.spec.ts`

**Interfaces:**
- Produces (owner only):
  - Menu: categories and items CRUD with drag-free reorder (up/down buttons), NL/EN fields, price in euros (stored in cents), tags (vegetarian, vegan, spicy, gluten, signature), photo upload through `@vercel/blob` `put()` (JPEG/PNG/WebP ≤ 5 MB), visible switch.
  - Content: the `content_blocks` editor (plain text fields per block and locale).
  - Gallery: upload, alt text NL/EN, reorder, delete.
  - Emails: per key and locale, edit the subject/intro; preview the rendered HTML; "send test to me"; a log table of the last 200 sends with a resend button for failures.
  - Every save writes `audit_log` and calls `revalidatePath` for the affected public pages.

- [ ] **Step 1: Write failing e2e tests** (the Blob client is mocked when `BLOB_READ_WRITE_TOKEN` is unset, storing to `public/uploads`):
  - changing the Kitfo price to 24.50 → `/nl/menu` shows "€24,50"
  - hiding a category → it's gone from the menu page
  - editing the `confirmed`/`nl` subject → the next booking's log row uses it
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: admin content`.

### Task 19: Reports, CSV export, staff accounts and activity log

**Files:**
- Create: `src/lib/reports.ts`, `src/lib/csv.ts`, `src/app/admin/(panel)/reports/page.tsx`, `src/app/api/admin/export/[kind]/route.ts`, `src/app/admin/(panel)/staff/page.tsx` + `actions.ts`, `src/app/admin/(panel)/activity/page.tsx`
- Test: `tests/unit/reports.test.ts`

**Interfaces:**
- Produces (owner only):
  - `coversByDay(db, from, to)` → `{date, bookings, guests}[]` (holding + completed statuses)
  - `rates(db, from, to)` → `{noShowRate, cancelRate}` (as fractions of non-requested bookings)
  - `busiest(db, from, to)` → guests by weekday × time
  - `sourceSplit(db, from, to)`
  - `toCsv(rows: Record<string, unknown>[]): string` (RFC 4180 quoting; prefix `'` to cells starting with `= + - @` against formula injection)
  - Export route `kind ∈ {reservations, guests}` with `from`/`to` → `text/csv` download, owner session required
  - Staff page: list, invite, change role, deactivate (the last active owner can't be deactivated)
  - Activity: `audit_log`, newest first, 100 per page

- [ ] **Step 1: Write failing tests:**
  - `coversByDay` sums the party sizes of 2 confirmed + 1 completed and ignores the cancelled one
  - `rates` with 1 no-show in 4 → `0.25`
  - `toCsv([{a:'=1+1'}])` contains `"'=1+1"`
  - deactivating the only owner throws `LastOwner`
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. Charts are HTML bars with % widths in the site colours.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: reports, export, staff`.

### Task 20: Supabase import and launch kit

**Files:**
- Create: `scripts/import-supabase.ts`, `docs/LAUNCH.md`
- Modify: `README.md`
- Test: `tests/unit/import.test.ts`

**Interfaces:**
- Produces:
  - `mapLegacy(row: { name; email; phone; date; time; guests: string; message; status: 'pending'|'confirmed'|'cancelled' }): CreateInput & { status }`:
    - the name is split at the first space (no space → last name `''`)
    - `guests` → integer (invalid → skipped and reported)
    - `pending` → `requested`, `confirmed` → `confirmed`, `cancelled` → `cancelled_by_restaurant`
    - `message` → `guestNote`, `source: 'staff'`, `locale: 'nl'`
  - The script reads only rows with `date >= today`, inserts with `override:true`, `notify:false`, and prints counts imported / skipped / duplicates (matched on email + date + time).
  - `docs/LAUNCH.md` is the owner checklist:
    1. Create a Neon database through the Vercel integration.
    2. Verify the domain in Resend and set `EMAIL_FROM`.
    3. Set all env vars.
    4. `npm run db:migrate && npm run db:seed`.
    5. Accept the owner invite.
    6. Set the real settings and check the Dutch texts.
    7. Upload real dish photos.
    8. Run the import.
    9. Switch the domain.
    10. Rotate the old Supabase/EmailJS keys and shut those services down.

- [ ] **Step 1: Write failing tests:**
  - `mapLegacy({name:'Anna de Vries',guests:'4',status:'pending',…})` → `firstName 'Anna'`, `lastName 'de Vries'`, `partySize 4`, `status 'requested'`
  - `guests:'abc'` → throws `SkipRow`
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Commit `feat: legacy import and launch kit`.

### Task 21: Final verification

**Files:**
- Test: `tests/e2e/full-journey.spec.ts`

- [ ] **Step 1:** Write a journey test:
  1. A guest books on `/en/reserve`.
  2. Staff log in, see the booking today, mark it arrived, seated, completed.
  3. The owner sees it in reports.
- [ ] **Step 2:** Run `npm run lint && npm run typecheck && npm test && npm run e2e -- --trace off`. Expected: all pass.
- [ ] **Step 3:** Run Lighthouse (mobile) against `npm run build && npm start` for `/nl` and `/nl/reserve`. Expected: performance ≥ 90, accessibility ≥ 95. Fix and re-run if below.
- [ ] **Step 4:** Commit `test: full journey`.
