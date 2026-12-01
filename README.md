# TAMORA — Find. Connect. Complete.

A responsive, standalone front-end MVP for a global services and freelance marketplace.

## Run locally

No build tools or package installation are required. Open `index.html` in a modern browser, or serve this folder with any static web server.

## Included in this updated front-end preview

- Responsive landing page and marketplace layout
- Opportunity cards with keyword, category and work-type filters
- Create-opportunity form
- Browser-local persistence for tasks created in this preview
- Category discovery, responsive navigation and modal interactions
- Initial TAMORA emerald, white and gold visual system
- English/Arabic language switch with RTL layout support for translated interface labels
- Persistent saved-opportunity list in the current browser
- Trust, identity-verification and payment readiness panels with clear integration status

## Important implementation boundary

This is the first front-end milestone, not a production marketplace. The sample opportunities are seed data, and newly created opportunities are saved only in the current browser using `localStorage`. There is no shared database, real user authentication, messaging, offer lifecycle, admin console, escrow, KYC provider, live exchange-rate feed, or payment processing in this build. The login and offer entry points are intentionally marked as pending backend integration rather than pretending to authenticate or charge users.

## Recommended production architecture

- Front end: React + TypeScript + accessible component system
- Backend: PostgreSQL with row-level authorization (e.g. Supabase) or equivalent managed backend
- Authentication: verified email/social login, session protection and account recovery
- Marketplace: tasks, offers, acceptance, in-progress/completed states, disputes and reviews
- Payments: provider abstraction; Pi Network integration through the official Pi SDK/server-side verification, plus region-appropriate card/local payment providers
- Security: server-side authorization, input validation, rate limits, audit logs, webhook signature verification and secret management

## Integration status and next implementation steps

The language selector is a starter English/Arabic interface layer, not a complete professional translation catalogue. The trust and payment panels are readiness indicators only. They do not verify identities, charge users, hold funds, or communicate with Pi Network or a payment provider. Pi payment must use the official Pi developer flow with server-side payment verification; card and local methods require approved provider accounts and webhook verification. A live PI/USD quote requires a selected, reliable market-data source and timestamped pricing rules.

## Before public launch

1. Provision the production database and configure environment secrets.
2. Implement real authentication and role-aware authorization.
3. Move task creation/search from local storage to the database.
4. Build offers, messaging, completion confirmation and reviews.
5. Integrate payment providers in sandbox, then complete provider verification and production approval.
6. Add admin moderation, reporting, dispute handling, privacy/terms and operational monitoring.
7. Run end-to-end tests with separate task-owner and freelancer accounts.


## Language expansion update
The language selector now includes 20 language choices: English, Arabic, Spanish, French, German, Portuguese, Russian, Chinese, Japanese, Korean, Hindi, Urdu, Turkish, Indonesian, Vietnamese, Italian, Dutch, Polish, Bengali, and Swahili. Arabic and Urdu use right-to-left layout. The current translation dictionaries cover the main landing-page navigation and hero copy; untranslated content remains in English. This is a staged localization foundation, not a claim that every page or dynamic message is fully translated.


## Product blueprint and launch checklist
See `docs/TAMORA_PLATFORM_BLUEPRINT.md` for the full product architecture and phased roadmap, and `docs/TAMORA_INTEGRATION_CHECKLIST.md` for integration and release gates. These documents describe planned capabilities; they do not mean external integrations are already connected.
