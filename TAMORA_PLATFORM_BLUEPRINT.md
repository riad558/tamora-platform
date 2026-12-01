# TAMORA — Global Marketplace Product Blueprint
Version: 1.0
Product principle: Trust Before Transactions
Brand: TAMORA — Find. Connect. Complete.

## 1. Product direction
TAMORA is a global marketplace for services, projects, and tasks. It supports both remote/digital work and local/on-site work. One account can hire and provide services.

## 2. Core marketplace
- Post a task/project with title, scope, category, budget or hourly rate, currency, deadline, remote/on-site mode, location, required skills, and attachments.
- Search and discover tasks, services, and providers with filters and sorting.
- Submit, edit, withdraw, compare, and accept proposals.
- Invite a provider directly to a private or public project.
- Save listings and providers; report suspicious listings.
- Support fixed-price, milestone-based, and hourly project types (hourly tracking is a later phase).

## 3. Workroom (required)
Every accepted proposal creates a private workroom containing:
- Contract summary, agreed scope, deliverables, price, dates, and change history.
- Secure project chat and file attachments.
- Milestone plan with due dates, amount, status, and evidence.
- Work submission, revision request, acceptance, and completion records.
- Activity timeline and notifications.
- Both parties confirm final completion; reviews unlock after completion.

## 4. Trust and safety
- Email verification and optional/required phone verification based on risk and region.
- Identity verification (KYC) through an approved external provider; store provider reference/status, not raw identity documents unless legally required and securely designed.
- Clear verification levels and badges; never imply identity verification when only email is verified.
- Risk signals: unusual account activity, repeated disputes, suspicious payment behavior, spam, duplicate accounts.
- Report/block tools, moderation queue, audit trail, and account appeals.
- Privacy controls, data retention rules, consent, and account deletion process.
- Terms, privacy policy, community standards, prohibited services, refund policy, and dispute policy.

## 5. Payments and financial operations
- Payment-provider abstraction so payment methods can vary by country.
- Pi Network integration through the official Pi developer flow, with server-side payment verification and idempotent callbacks.
- Card/local payment providers selected per supported country, subject to provider availability and approval.
- Payment intent, authorization/funding, capture/release, refund, chargeback, and payout states must be recorded separately.
- Milestone funds must be confirmed as funded before work begins.
- Platform must not claim to provide escrow or custody unless the legal structure and payment provider explicitly support it.
- Fees and taxes displayed before confirmation; downloadable invoices/receipts.
- Wallet ledger with immutable transaction entries, available/pending/held balances, and payout history.
- PI/USD display must show source, timestamp, quote currency, and fallback behavior; never hard-code a fixed PI price.

## 6. Profiles and discovery
- Public profile: display name, photo, bio, country/time zone, languages, skills, experience, availability, rates, completed work, rating, reviews, and optional portfolio.
- Provider search with skills, category, language, location, availability, rating, and price filters.
- Structured service listings/packages inspired by productized-service marketplaces, without copying competitor layouts or text.

## 7. Internationalization
- English default.
- Arabic and Urdu RTL; all other languages LTR unless language-specific requirements dictate otherwise.
- Translation keys for every page, validation message, email, notification, system status, and payment state.
- Locale-aware dates, numbers, currencies, pluralization, and time zones.
- Human review of translations before production. The current 20-language selector is a starter only; it is not full-site localization.

## 8. Admin and operations
- Admin dashboard with user, listing, proposal, contract, payment, payout, dispute, KYC status, and report queues.
- Role-based access control; separate support, moderation, finance, and super-admin permissions.
- Manual review tools with reason codes and audit logs.
- Refund, payout hold, account restriction, and dispute actions require permission checks and audit records.
- Metrics: activation, time-to-first-response, proposal conversion, completion rate, dispute rate, fraud loss, and repeat usage.

## 9. Recommended data model
Profiles, tasks, offers, contracts, milestones, conversations, messages, attachments, submissions, revisions, reviews, reports, disputes, verification_records, payment_intents, transactions, ledger_entries, payouts, notifications, admin_actions, audit_logs.
Use foreign keys, constraints, indexes, row-level security, and server-side authorization. Never trust client-side role or payment status.

## 10. Delivery phases
### Phase A — MVP foundation
Authentication, profiles, tasks, search, offers, acceptance, contract/workroom, status transitions, completion confirmation, reviews, admin moderation basics.
### Phase B — Trust and collaboration
Chat, file uploads, reports, dispute workflow, email notifications, phone verification, provider-backed KYC.
### Phase C — Payments
Sandbox payment adapter, Pi testnet integration, card/local provider sandbox, milestone funding/release/refunds, ledger, invoices, payouts, webhook verification.
### Phase D — Growth
Service packages, direct invitations, portfolio, advanced search, saved providers, referrals, analytics, subscriptions if commercially justified.
### Phase E — Global scale
Translation QA, localization, regional payment coverage, tax/compliance review, accessibility, performance, monitoring, incident response.

## 11. Non-negotiable engineering rules
- Preserve the existing Supabase project and current data.
- Apply database changes as reviewed migrations; do not drop or recreate existing tables.
- Keep service-role keys and provider secrets server-side only.
- Verify every payment and webhook on the server; use idempotency keys.
- Enforce ownership and permissions in database policies and server functions.
- Test two separate accounts (client and provider), including failure and dispute paths.
- Do not advertise KYC, escrow, payments, or language support as live until end-to-end tests pass.

## 12. Current implementation boundary
The supplied ZIP is a standalone HTML/CSS/JavaScript front-end preview. Its task persistence is browser-local. It does not yet implement production authentication, shared database operations, chat, contracts, KYC, payment processing, escrow, payouts, or a live exchange-rate service. The 20-language selector and partial landing-page translations are a localization starter, not complete translations.
