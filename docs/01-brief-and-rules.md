Read in: **English** | [Bahasa Indonesia](01-brief-and-rules.id.md)

# 01 — Project Brief & Business Rules: Travel Galaxy

- **Status:** v1.2 — Validated with Client Answers (2 open technical confirmations remaining)
- **Last Updated:** 2026-12-30
- **Primary Stack:** Next.js (TypeScript), Laravel REST API, PostgreSQL
- **Supported Locales:** Indonesian (`id`, default) & English (`en`)
- **Related Docs:** `02-flows.md` · `03-schema.dbml` · `04-openapi.yaml` · `adr/`

---

## 1. Project Overview & Business Goal

Many prospective customers booking **Tirtayatra** and **hotel packages** in Bali prefer confirming availability and details over WhatsApp rather than creating an account first. However, purely manual chat workflows lead to lost leads, inconsistent pricing, messy payment tracking, and zero reporting visibility.

**Travel Galaxy** bridges this gap with an **approval-first web-to-WhatsApp-to-web-payment** model:
- Preserves low-friction booking via **unauthenticated guest checkout** (no forced registration).
- Persists every inquiry in PostgreSQL with a **unique booking code** and **price snapshot** before redirecting the customer to WhatsApp.
- Opens a token-gated **web payment page (`/pay/{payment_token}`)** supporting **QRIS** and **Bank Transfer** only *after* an admin approves availability.
- Protects historical transaction records and keeps payment processing decoupled for clean scalability.

---

## 2. MVP Scope

### In-Scope
- **Tirtayatra** and **hotel package** catalog with category filters, price filters, and keyword search.
- Bilingual support (`id` and `en`) with localized URLs/slugs and automatic **Indonesian (`id`) fallback** when English content is missing or untranslatable.
- Unauthenticated **guest checkout** form that persists the inquiry as `pending_wa` and generates a pre-filled WhatsApp deep link.
- Admin panel for managing categories, packages, localized translations, availability approval (with a 1-click WA link carrying `/pay/{payment_token}`), status updates, and summary reports.
- Token-gated **web payment page (`/pay/{payment_token}`)** supporting **QRIS** and **Bank Transfer** (100% full payment only, recorded in a dedicated `payments` table).
- Transaction history tracking and summary reports grouped by status and period.

### Out-of-Scope
- Customer accounts, login, and customer-side booking dashboards.
- Automated server-side WhatsApp messaging (*WhatsApp Business API*).
- Real-time inventory syncing with external hotel systems (OTA / channel managers).
- Multi-item shopping cart (MVP is strictly **1 inquiry = 1 package**).
- Down payments (DP) / installment schemes (MVP is **100% full payment only**).
- *Note: Automated payment gateway webhook vs. semi-manual proof-of-payment upload is pending final client confirmation (see Section 7).*

---

## 3. Actors & Permissions

| Actor | Authentication | Core Permissions |
|---|---|---|
| **Guest Customer** | None (Checkout) / Token (Payment) | Browse published catalog (`id`/`en`), submit guest checkout, continue discussion on WhatsApp, and—only after admin approval—open `/pay/{payment_token}` to pay via QRIS or Bank Transfer. |
| **Admin / Owner** | Required | Manage packages and translations, review inquiries, approve availability (`pending_wa` → `waiting_payment`) and send the payment link via WA, verify manual payments (if Option B), update terminal statuses, and view reports. |
| **Payment Gateway** *(conditional — Option A only)* | Webhook Signature | Issue dynamic QRIS / Virtual Account charges and deliver signed payment status callbacks (`paid` / `expired` / `failed`). |

---

## 4. Core Business Rules

- **BR-01 — Unauthenticated Guest Checkout:** Bookings do not require a customer account (`user_id` is nullable). Required inputs: full name, active WhatsApp number, departure/check-in date, participant or unit count (`pax >= 1`), and selected package (`1 inquiry = 1 package`). Special notes are optional.
- **BR-02 — Persist First, Redirect to WhatsApp:** Upon form submission, the frontend must call the API before opening WhatsApp. The backend only returns the `wa.me` deep link after storing the booking with initial status `pending_wa` and a short human-readable booking code (example format: `TG-YYYYMMDD-XXXX` with a random suffix). Submitting an inquiry neither locks quota nor creates a payment charge.
- **BR-03 — Strict Status Transitions (Full Payment & Approval-First):** Status updates are only permitted along valid paths (no DP/installment states and no ambiguous intermediate `pending` label):
  - `pending_wa` → `waiting_payment` (admin approves availability), `expired`, or `cancelled`
  - `waiting_payment` → `confirmed` (100% full payment verified), `expired`, or `cancelled`
  - `confirmed`, `expired`, and `cancelled` are terminal states in MVP and cannot be reverted through standard status update forms.
- **BR-04 — Price & Package Name Snapshots:** Base package pricing is flat and controlled by admins per business terms (no age-tier or seasonal pricing matrix in MVP). Unit price, estimated total, currency, and package name must be copied into the booking record at submission time (`unit_price_snapshot`, `total_amount_snapshot`, `package_name_snapshot`). Later catalog edits must never alter historical bookings.
- **BR-05 — Server-Side Price Resolution:** The frontend may display an estimated total for UX, but the API must always resolve the authoritative price from the database on submit (ignoring any price fields sent by the client payload).
- **BR-06 — Localization, Fallback & Unique Slug Rules:** Every package must have a default Indonesian (`id`) translation before it can be published. The combination `(language_code, slug)` must be unique. On the English (`en`) storefront, if a package lacks an `en` translation (or uses untranslatable Indonesian proper nouns), the API **falls back to the Indonesian (`id`) text** instead of hiding the package, returning `resolved_locale` (e.g., `"id"` or `"en"`) for clean UI and SEO canonical handling.
- **BR-07 — Safe Deletion Policy:** Packages or categories referenced by existing bookings cannot be hard-deleted. The database enforces `ON DELETE RESTRICT`; retirement uses soft deletes (`deleted_at`) or an inactive flag (`is_active = false`).
- **BR-08 — Expiry Windows (MVP Assumption):** A `pending_wa` inquiry without follow-up for more than 24 hours may be marked `expired`. A `waiting_payment` booking that passes `payment_expires_at` (default: 24 hours after admin approval) may be marked `expired`. Admins trigger this manually in MVP, with design readiness for a scheduled expiry job in a later phase.
- **BR-09 — Centralized Sensitive Configuration:** Admin WhatsApp numbers (`WHATSAPP_ADMIN_NUMBER`), payment gateway API keys/webhook secrets, and live bank account details are kept strictly in server environment variables or secure database configuration—never hardcoded in frontend code or committed to public Git repositories.
- **BR-10 — Approval-First Token-Gated Payment Link:** Customers must never access payment instructions while a booking is still `pending_wa`. When an admin approves availability (`waiting_payment`), the backend generates a cryptographically random `payment_token` (32+ characters, stored hashed as `payment_token_hash`), sets `payment_expires_at`, records `approved_at`/`approved_by`, and builds `/pay/{payment_token}` for the admin to send via WhatsApp. The short `booking_code` is for human chat reference only and never grants sole access to `/pay/*`. Once a booking reaches `confirmed`, `expired`, or `cancelled`, the token is invalidated.
- **BR-11 — Deferred Payment Initiation & Decoupled Payment Record:** QRIS / Bank Transfer payment details or gateway charges are only created when the guest opens `/pay/{payment_token}` and selects a payment method—never at initial `pending_wa` inquiry. Payment records live in a dedicated `payments` table linked to `bookings` (`payment_method_type`: `qris` / `bank_transfer`, `amount`, `status`, plus gateway reference or private proof path), ensuring clean transitions between manual verification and automated gateways without refactoring `bookings`.

---

## 5. Edge Cases & Expected System Behavior

| Scenario | Risk | Expected Behavior |
|---|---|---|
| Guest submits the form and closes WhatsApp without sending a chat | Abandoned leads pile up | Record remains `pending_wa` without locking quota or generating a gateway charge; queued for follow-up or marked `expired` after timeout. |
| Guest closes the original browser tab while chatting on WhatsApp | Lost redirect flow | Primary handoff relies on the admin sending `/pay/{payment_token}` directly inside WhatsApp via a 1-click template after approval. |
| Double-click or bot spam on the public checkout form | Duplicate records & elevated DB load | Frontend disables submit while pending; API enforces per-IP rate limiting (`429`) and rejects identical submissions within a short window. |
| Package is deactivated or price changes while the guest fills the form | Booking references stale price or inactive package | API rejects inactive packages (`409`/`422`); if price changed, API persists the latest DB price and returns the updated amount. |
| Inconsistent WhatsApp number formats (`0812...`, `+62 812...`, `62812...`) | Broken `wa.me` links & inconsistent records | Backend normalizes phone numbers to international digits without symbols (`628...`) before validation and storage. |
| Special characters or emojis in customer name or notes | Malformed or truncated WhatsApp link | Server applies proper URL encoding when assembling the pre-filled deep link message. |
| Attempt to enumerate bookings or payment pages via sequential IDs or short `booking_code` | Exposure of guest PII | Public endpoints never expose records by sequential integer `id`. `/pay/{payment_token}` strictly requires the high-entropy random token (stored hashed) and rate limiting. |
| Guest opens `/pay/{payment_token}` before approval, after expiry, or after payment completes | Unauthorized or duplicate payment attempt | API rejects access with `403`/`410`/`409` and a safe status message without exposing other booking PII or creating a new charge. |
| Duplicate payment click or duplicate gateway webhook callback *(Option A)* | Double charging or duplicate status transition | Charge initiation checks for an active unpaid payment record; webhook handler enforces signature verification and idempotency so a booking is marked `confirmed` only once. |
| Invalid, oversized, or blurry proof-of-payment upload *(Option B)* | Malicious upload, storage bloat, or stalled verification | Restrict MIME types/file size, store in private storage (never public URLs), and allow admin to reject with a reason so the guest can re-upload while still `waiting_payment`. |
| Package lacks an `en` translation (or uses untranslatable Indonesian proper nouns) | Broken link (`404`) or missing catalog items on `/en` | API returns the default `id` translation with `resolved_locale: "id"`. Frontend renders cleanly and points the SEO canonical tag to the primary `id` URL when content is identical. |
| Large group or custom itinerary requests | Outside standard flat package rules | Captured in `customer_notes`; handled manually by admin during WhatsApp confirmation before approving payment. |

---

## 6. Non-Functional Constraints (Summary)

- **Security:** Strict server-side input validation, protected token/session auth for admins, CORS restricted to the frontend origin, rate limiting on all public `POST` and `/pay/{token}` endpoints, hashed `payment_token_hash`, plus either webhook signature validation *(Option A)* or private object/disk storage for receipts *(Option B)*.
- **Minimal Auditability:** Record timestamps and actor references across key lifecycle transitions (`approved_at`, `approved_by`, `paid_at`, `confirmed_at`, `cancelled_at`).
- **Performance & SEO:** Public catalog pages use SEO-friendly rendering (SSR/ISR) in Next.js with locale-prefixed routes (`/id/...`, `/en/...`), canonical handling for `id` fallback, and `noindex` headers/meta tags on `/pay/*` routes so payment links are never indexed by search engines.

---

## 7. Resolved Client Decisions & Remaining Open Questions

### Resolved Client Decisions

| # | Topic | Confirmed Decision | Date | Impact on Design |
|---|---|---|---|---|
| 1 | Multi-package cart | Single package per inquiry only | 2026-12-29 | Keeps MVP simpler; `bookings` references `package_id` directly without a `booking_items` table. |
| 2 | Pricing structure | Flat package price controlled by admin per travel T&C | 2026-12-29 | No seasonal/age-tier matrix tables; reinforces mandatory `unit_price_snapshot`. |
| 3 | Down payment (DP) | Full payment (`confirmed`) only | 2026-12-29 | No DP/installment states needed in `BR-03` or `02-flows.md`. |
| 4 | Missing `en` translation | Fall back to Indonesian (`id`) text | 2026-12-29 | `BR-06` returns `id` fallback with `resolved_locale` instead of hiding items. |
| 5 | Web payment flow | Guests pay on-web via **QRIS** or **Bank Transfer** after WA approval | 2026-12-29 | Added `BR-10` & `BR-11` (approval-first `/pay/{payment_token}` + decoupled `payments` table). |

### Remaining Open Questions (Confirm Before Finalizing `03-schema.dbml` & `04-openapi.yaml`)

1. **Payment verification mode:** Should web payments use **Option A — Automated Payment Gateway** (dynamic QRIS / Virtual Account with webhook auto-confirmation), or **Option B — Semi-Manual** (static QRIS / bank account details + receipt upload verified by admin)?
2. **Per-booking price override:** Does admin pricing adjustment apply **only to the catalog price** (for future bookings), or can an admin also **override the final payable amount on an individual `pending_wa` booking** after WhatsApp negotiation (before clicking Approve)?
