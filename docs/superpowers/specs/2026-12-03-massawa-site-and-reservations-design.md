# Massawa: new website and reservation system — design

Date: 2026-12-03
Status: draft v2 (no table plan; bilingual content), waiting for owner approval

## 1. Intent

Massawa (Eritrean and Ethiopian restaurant, Amsterdamsestraatweg 54, 3513 AG Utrecht) wants to replace its current website with a new, high-end site and its **own** reservation system, comparable in features to reserver.nl. It is for Massawa only, for now.

Why: the current site (v0-generated Next.js + Supabase + EmailJS) looks generic, and its booking setup is unsafe. Anyone can read and delete all reservations through the public API, the admin password is checked in the browser, and secrets are committed in the repository. The restaurant also has no real control over capacity, tables, opening exceptions or guest history.

What success looks like:
- Guests book a table in under a minute on a phone and get an email confirmation straight away.
- The restaurant never gets more guests than it can seat, and staff run a busy evening from one screen.
- Every rule (hours, capacity, closures, booking window, party size, email texts) can be changed by the owner in the admin panel without a developer.
- The site looks like the approved mockup (section 5) and feels premium.

## 2. Goals, non-goals, anti-goals

**Goals**
- New public website: Home, Menu, About, Gallery, Visit/Contact, Reserve, Manage my booking, Privacy.
- Online reservations with live availability based on opening hours and capacity (guest counts; no table plan).
- Admin panel: today view, reservation list, manual bookings and walk-ins, all settings, guests, waitlist, menu and content editing, email texts, reports, staff accounts.
- Emails via Resend: confirmations, changes, cancellations, reminders, waitlist offers, optional post-visit email, staff notifications.
- Dutch and English for the site and guest emails.

**Non-goals (explicitly out)**
- Payments, deposits or prepayment.
- SMS of any kind.
- The phone/voice agent (Retell/Vapi). It is not carried over.
- Multiple restaurants or reselling the system to others.
- Online food ordering, delivery or takeaway.
- Native mobile apps.

**Anti-goals (a failure even if it "works")**
- More guests booked in a slot, or in the room at once, than the owner allows.
- Any guest data reachable without staff login.
- Staff locked out or the admin unusable on a phone or tablet during service.
- A site that looks like a generic template, or a slow site on mobile.
- Settings that only a developer can change.

## 3. Constraints

- **Stack (owner's choice):** Neon (Postgres) for the database, Resend for email.
- **Hosting:** Vercel (the restaurant already uses it). Scheduled jobs run on Vercel Cron.
- **New private GitHub repository** `massawa-restaurant` in the owner's account. The old repo stays as it is until launch.
- **Time zone:** every date and time is Europe/Amsterdam. The database stores timestamps in UTC; all rules and displays use Amsterdam time, including daylight-saving changes.
- **GDPR:** consent for storing guest data, a privacy page, and the ability to export and delete a guest's data.
- **No secrets in the repository.** All keys live in Vercel environment variables, with a documented `.env.example`.
- **Real dish photos:** the current dish images look like stock or AI images. The owner will supply real photos. Until then the current images are used, and every image can be replaced from the admin panel.

## 4. Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | One Next.js (App Router, TypeScript) app on Vercel: public site, booking flow and admin in one codebase. Neon + Drizzle ORM, Resend, Vercel Cron, server-side staff login. Menu and page texts are edited in the admin panel. | One repo and one deployment, and it fits the existing Vercel setup. Everything is custom-built, so the admin panel is real work. |
| B | Separate website and standalone booking API. | Only pays off if several restaurants or apps share the backend. Twice the work and hosting for one restaurant. |
| C | Approach A plus a headless content system (e.g. Sanity) for the menu and texts. | Nice editing, but another service and login to manage. The admin panel can do this. |

The owner picked **A**.

## 5. Visual design (approved)

Approved mockup: "Massawa Style Directions", version 3 (https://claude.ai/artifact/MoqUqwVH3PeDuauB4FPQeW). It was inspired by a Dribbble restaurant template the owner liked ("Maestro"), adapted to Massawa. Do not copy that template's assets or branding.

- **Colours:** cream `#fbf4e2` page ground, paper `#fffaf0` inside the frame, forest green `#2f4a2a` (primary), deep green `#263d23` (footer, bands), saffron orange `#e88a1a` (accent), ink `#24301f`, muted `#5d6655`, line `#e7dcc2`, gold frame line `#d9a75c`.
- **Type:** Jost throughout. Headings are uppercase and mix light (300) and bold (700) words, sometimes with the bold words in orange.
- **Signature elements:**
  - the site sits inside a thin gold rounded frame
  - outlined section labels with small dots on each corner ("Welcome", "Our story", "Schedule", "Menu")
  - buttons with a solid offset shadow (green button with an orange shadow; outline button with a sand shadow)
  - the hero dish shown as a large round plate with a white rim, a green round badge (dish count) and a dashed round stamp ("Daily fresh injera")
  - dish cards with round photos and a price pill
  - a green band with a translucent card for opening hours
  - a photo collage with rounded corners for the story section
  - a closing call-to-action block with a round photo bleeding off the edge
- **Booking bar** directly under the hero: guests, date, available times as buttons, Continue.
- Works from 360px wide. On phones the plate comes first, then the text, then the booking bar.
- The owner's real dining-room photo is used for the story section.

## 6. Public website

- **Home:** as in the mockup.
- **Menu:** categories from the current menu (Breakfast & Lunch, Appetizers, Chicken, Beef, Lamb, Vegetarian, Traditional Beverages, wines, beers, soft drinks, Desserts, Fruit Shakes). Each item has a name (with an optional Amharic/Tigrinya name), a description, a price and an optional photo. Diet and allergen tags: vegetarian, vegan, spicy, gluten. Data comes from the database, and the current 79 items are seeded from `components/menu.tsx` of the old repo.
- **About:** story, the coffee ceremony, room photos.
- **Gallery:** photos managed in the admin panel.
- **Visit/Contact:** hours (generated from the settings, so they're always correct), address with a map link, phone, email, and a contact form whose message is emailed to the restaurant.
- **Reserve:** the full booking flow (section 7).
- **Manage my booking:** reached through a secure link in every guest email.
- **Privacy & cookies:** the site uses no tracking cookies. Analytics are Vercel Analytics (cookieless).
- **Languages:** Dutch is the default, English is switchable, and the URLs carry the language (`/nl/...`, `/en/...`).
- **SEO:** per-page metadata, Open Graph images, `Restaurant` structured data (hours from settings), sitemap. Keep the existing Google site verification.

## 7. Reservation system

### 7.1 Settings (all editable by the owner in the admin)

- **Service periods per weekday:** one or more per day (e.g. Dinner 17:00–23:00), each with a "last booking time" (current: 21:30) and an on/off switch. Current hours: every day 17:00–23:00, kitchen closes 22:00, last booking 21:30.
- **Slot interval:** 15 or 30 minutes (default 30).
- **Visit length by party size ("table time"):** e.g. 1–2 guests 90 min, 3–4 guests 120 min, 5+ guests 150 min (defaults, editable).
- **Pacing:** the maximum number of guests who can *arrive* in one slot (default 20), to protect the kitchen.
- **Booking window:**
  - how many days ahead (default 30)
  - minimum notice before the time (default 2 hours)
  - a switch for same-day booking (the current site closes same-day booking, so the default is **off**)
- **Party size online:** minimum 1, maximum 10 (defaults). Above the maximum, the guest sends a **group request** instead (up to a hard limit, default 30), and staff approve or decline it.
- **Confirmation mode:** automatic (default) or every booking needs staff approval.
- **Closures and exceptions:**
  - closed dates or date ranges (holidays), with a reason shown to guests
  - special hours for a date
  - blocking a single service period for a date, or lowering the capacity for a date (e.g. a private event)
- **Change and cancel policy:** guests can change or cancel online up to X hours before (default 3). After that the link tells them to call.
- **Waitlist:** on/off. How long a waitlist offer stays reserved (default 30 minutes).
- **Emails:** sender name, reply-to address, staff notification address(es), reminder timing (default 24 hours before), post-visit email on/off (default off), and the editable texts (section 7.6).
- **Restaurant details:** name, address, phone, email and social links, used across the site and emails.
- **Guest data retention:** guests with no visits for N months are anonymised automatically (default 24).

### 7.2 Capacity instead of tables

The owner decided that **tables are not managed in the system**: no table plan, no table assignment, no combinations. Staff seat guests themselves on the night. Availability works on **guest counts** only, with two limits set in the admin:
- **Pacing:** the most guests who can *arrive* in one slot (default 20). This protects the kitchen.
- **Room capacity:** the most guests who can be *in the restaurant at the same time* (default 60; the owner sets the real number). This protects the room.

Both can be overridden for a specific date (e.g. a quieter Monday, or fewer seats during a private event).

### 7.3 Availability rule

A time is offered to a guest when all of these hold:
1. It falls inside an open service period, on or before the last booking time, and inside the booking window and notice period, and the date is not closed.
2. The number of guests arriving in that slot, plus this party, stays at or under the pacing limit.
3. At every moment from the start of the visit to its end (start + table time), the number of guests present, plus this party, stays at or under the room capacity.

**No double booking:** creating or changing a reservation re-checks both limits inside one database transaction that locks the date's capacity (e.g. a per-date lock row), so two guests clicking at the same moment can't both take the last places. The loser gets "this time was just taken" and fresh times.

Staff may **override** (book above pacing or room capacity) from the admin, with a visible warning.

**Which bookings hold space:** `requested`, `confirmed`, `arrived` and `seated` bookings, plus active waitlist offers (7.5), all count toward both limits. A `requested` booking holds space until staff decide, or until it expires automatically after a set time (setting, default 48 hours, and never later than 24 hours before the booking). Expired requests become `declined`, and the guest is emailed. *(Designer's call.)*

**Group requests above the online maximum** are approved or declined by staff, who can see the capacity effect and override if needed. *(Designer's call.)*

**Closing time:** the last booking time limits *start* times only. A visit counts toward room capacity for its full table time, cut off at the service period's closing time. *(Designer's call.)*

### 7.4 Reservation lifecycle

Statuses:
- `requested` (group request, or approval mode)
- `confirmed`
- `arrived`
- `seated`
- `completed`
- `no_show`
- `cancelled_by_guest`
- `cancelled_by_restaurant`
- `declined`

Each reservation stores:
- date and time
- party size
- guest
- notes from the guest
- internal staff notes
- source (website / phone / walk-in / staff)
- language
- created and updated times
- a history of every change (who, what, when)

### 7.5 Guest booking flow

1. Party size, date and time (times load live). Group sizes switch the flow to "request".
2. Details:
   - first and last name
   - email
   - phone
   - optional note (occasion, allergies, high chair)
   - privacy consent checkbox (required)
   - newsletter opt-in (unchecked; stored only, no newsletter sending in scope)
3. Confirmation screen, then the confirmation email with an `.ics` calendar file and the "manage my booking" link.

Protection: rate limiting per IP on the availability and booking endpoints, a hidden honeypot field, and server-side validation of every field.

**Manage my booking:** a secure random token link. It shows the booking, and lets the guest change the party size, date or time (re-checks availability) or cancel, within the policy window.

**Waitlist:**
- When the guest's time is full, they can join the waitlist for that date with a preferred time range.
- When capacity frees up, the first guest on the list whose party fits the freed space and whose time range includes an available time gets an email offer. The offer is a temporary hold on that time for their party, created inside the same locking transaction as bookings, so no one else can take those places during the offer period. *(Designer's call.)*
- If they don't take it, the next guest gets the offer.
- Staff see the waitlist in the today view and can book someone from it manually.

### 7.6 Emails (Resend)

Every email is in the guest's language, uses one branded layout in the site style, and has editable subject and intro text per language in the admin.

| Email | To | When |
|---|---|---|
| Booking confirmed | guest | on confirmation (incl. `.ics` and manage link) |
| Request received | guest | group request or approval mode |
| Request approved / declined | guest | staff decision |
| Booking changed | guest | after a change by the guest or staff |
| Booking cancelled | guest | after a cancellation by either side |
| Reminder | guest | X hours before (default 24), via an hourly cron job; sent once |
| Waitlist offer | guest | when places free up |
| Thank you / feedback | guest | next day, only if switched on |
| New booking / request / cancellation | restaurant | immediately |
| Daily overview | restaurant | every day at 15:00 (time editable): tonight's bookings |
| Contact form message | restaurant | on submit |

Failed sends are logged and shown in the admin, with a "resend" button.

## 8. Admin panel

Login at `/admin` with email and password: passwords are hashed, sessions are server-side in a secure http-only cookie, and there's a password reset by email. Every admin page and admin API checks the session on the server. It works well on a tablet and a phone.

**Roles**
- **Owner:** everything, including settings, staff accounts, reports and data deletion.
- **Staff:** today view, reservations, walk-ins, guests (view, add notes), waitlist. No settings, staff or deletions.

**Sections**
- **Today:**
  - a list of the evening's bookings, grouped by time, with party size, notes and tags
  - a timeline of guests expected and present per slot, against pacing and room capacity
  - status buttons (arrived, seated, completed, no-show)
  - quick "walk-in" and "phone booking"
  - counters: covers booked, seated and still expected
  - the date can be switched to any day
- **Reservations:** search by name, email or phone; filter by date range, status and source; open, edit, cancel, or add an internal note.
- **New booking (staff):** same rules as online, with an override option and an "email the guest" switch.
- **Waitlist:** entries per date, with offer status.
- **Guests:**
  - one profile per guest, matched by email (or phone if no email)
  - visit count, last visit, no-show count, notes, allergies, tags (VIP, regular, …)
  - full booking history
  - merge duplicates
  - export a guest's data
  - delete/anonymise a guest
- **Settings:** every setting in 7.1, plus closures and exceptions on a calendar.
- **Menu:** categories and items (order, name, description, price, tags, photo, visible yes/no).
- **Content:** home, about and gallery texts and photos per language. Photos are uploaded to Vercel Blob.
- **Emails:** edit texts per language, preview, send a test, and see the send log.
- **Reports:**
  - covers and bookings per day/week/month
  - no-show and cancellation rates
  - busiest days and times
  - source split
  - CSV export of reservations and guests
- **Staff accounts (owner):** invite by email, set the role, deactivate.
- **Activity log:** who changed what, and when.

## 9. Data model (outline)

- `settings` (single row of typed settings; JSON per group is fine)
- `service_periods`
- `closures`
- `guests`
- `reservations`
- `capacity_overrides` (per-date pacing/room capacity)
- `date_locks` (or another per-date lock for booking transactions)
- `reservation_events` (history)
- `waitlist_entries`
- `email_templates`
- `email_log`
- `menu_categories`, `menu_items`
- `pages` / `content_blocks`
- `gallery_images`
- `staff_users`, `sessions`, `password_resets`
- `audit_log`

Indexes on the reservation date/time and status, the guest email/phone, and the manage tokens.

## 10. Launch and migration

- Import **upcoming** reservations from the current Supabase table once at launch, so no booking is lost. Past ones are optional. Mapping: `name` is split into first and last name at the first space, `guests` text becomes a number, `pending` becomes `requested`, and `confirmed`/`cancelled` map directly. Imported bookings are inserted as they are, even if they exceed the new limits; any that do are flagged in the today view for staff. *(Designer's call.)*
- Owner actions needed before launch: verify the sending domain in Resend (DNS records), connect the new repo to Vercel and create the Neon database (or let Vercel's Neon integration do it), and give a one-time export of the Supabase `reservations` table, or its connection details, for the import.
- Seed the menu from the old repo, and the current hours and phone number from the old site.
- Switch the domain on Vercel to the new project once the owner approves the preview.
- After launch, rotate the old keys and shut down the old Supabase project and EmailJS templates (owner action).

## 11. Quality

- Automated tests for the availability rule: edge cases around the last booking time, closing time, daylight-saving changes, pacing, room capacity over overlapping visits, the notice period, closures, date overrides, held requests and waitlist offers, and two bookings at once.
- End-to-end test of the guest booking flow, change, cancel, and the admin today view.
- Every pull request deploys a Vercel preview linked to a Neon branch database.
- Lighthouse on mobile: performance 90+ and accessibility 95+ on Home and Reserve.

## 12. Calls made by the designer (owner can change)

- Dutch as the default language, with English as the second. All guest-facing content (menu, gallery captions, page texts, emails) is stored in both languages. The designer writes the Dutch menu descriptions and texts; the owner checks them before launch. Dish names (Kitfo, Tibs, …) stay as they are.
- Default setting values: 30-minute slots, table times 90/120/150, pacing 20, room capacity 60 (to be set to the real number), 30 days ahead, 2 hours notice, same-day off, online party size 1–10, group requests up to 30, auto-confirm, change/cancel until 3 hours before, waitlist on with a 30-minute hold, reminder 24 hours before, post-visit email off, anonymise after 24 months, daily overview at 15:00.
- Spam protection with rate limiting and a honeypot, with no captcha by default.
- Newsletter opt-in is stored but no newsletter is sent (out of scope).
- Vercel Blob for photo uploads, Vercel Analytics (cookieless) for traffic.

## 13. Left to the builder

- Libraries for UI components, auth/session handling, forms, i18n and email templating (e.g. shadcn/ui, a hand-rolled or library session layer, React Email). Constraints: server-side sessions, no client-trusted auth.
- The exact screen layouts of the admin panel, as long as they follow the site's visual system in a calmer, denser form.
- Project structure, test tooling and CI details.
