# TAMORA — Integration & Launch Checklist

## Supabase
- [ ] Keep existing project and tables; inspect current schema before migrations.
- [ ] Configure Auth providers, email confirmation, password reset, session handling.
- [ ] Add/verify RLS policies for profiles, tasks, offers, contracts, messages, payments.
- [ ] Add server-side functions for sensitive transitions.
- [ ] Configure private file storage buckets and signed access.

## Marketplace
- [ ] Client/provider dual-role profile.
- [ ] Task creation, editing, cancellation before acceptance.
- [ ] Offers, acceptance, contract snapshot.
- [ ] Workroom and project chat.
- [ ] Milestones and submission/revision/approval lifecycle.
- [ ] Completion confirmation and reviews.
- [ ] Reports, disputes, moderation and audit history.

## Payments
- [ ] Pi developer credentials and testnet environment.
- [ ] Official Pi SDK client flow and server-side payment verification.
- [ ] Card/local payment provider selection by country.
- [ ] Sandbox checkout, webhook signature validation, idempotency.
- [ ] Refunds, chargebacks, payout states, fees, receipts and ledger.
- [ ] PI/USD provider, quote timestamp, stale-price fallback and clear disclosure.
- [ ] Legal review before holding or safeguarding customer funds.

## Verification and security
- [ ] Email verification and recovery.
- [ ] Phone verification provider and country coverage.
- [ ] KYC vendor selection, consent, retention and deletion design.
- [ ] Risk scoring, rate limits, abuse reporting and moderation.
- [ ] Secrets stored server-side; no service-role key in browser.
- [ ] Admin role separation and audit logs.

## Global experience
- [ ] Complete translation catalogue for all 20 selected languages.
- [ ] Human QA for RTL, dates, numbers, currencies and plural forms.
- [ ] Accessibility, keyboard navigation and screen-reader labels.
- [ ] Responsive testing on mobile, tablet and desktop.
- [ ] Legal pages, support contact, privacy, terms, prohibited services and dispute policy.

## Release gates
- [ ] Test with two independent accounts.
- [ ] Test failed payment, duplicate webhook, refund, dispute and account restriction.
- [ ] Verify database permissions with unauthorized users.
- [ ] Back up production data before migrations.
- [ ] Deploy staging first; production only after sign-off.
