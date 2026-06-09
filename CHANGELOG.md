# CHANGELOG

All notable changes to NicheFutures Exchange are documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a race condition in the next-of-kin consent chain where concurrent approval requests from multiple family members could deadlock the escrow release (#1337)
- Operator approval routing now correctly handles cemetery operators who have jurisdiction over multiple sites — was causing duplicate notifications on multi-site portfolios
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Launched pre-need listing workflow with configurable hold periods and a staged title transfer queue; operators can now set custom approval windows before a listing goes live on the exchange (#892)
- Rewrote the niche valuation model to factor in columbarium tier, facing direction, and proximity to ancestral hall — pricing suggestions are noticeably better now especially for premium Hong Kong sites
- Added escrow milestone webhooks so downstream integrations can react to consent chain status changes without polling
- Performance improvements

---

## [2.2.3] - 2026-01-08

- Patched mausoleum crypt transfer flow that was failing silently when a cemetery operator had not yet registered their approval delegate in the system (#441); users were getting stuck waiting with no error
- Title registry sync no longer clobbers pending transfer records when an operator pushes a bulk update — took a while to track this one down
- Improved search filtering on listing type (niche vs. crypt vs. pre-need) and added sort by price-per-unit which people had been asking about for months

---

## [2.1.0] - 2025-08-19

- First pass at the secondary market order book — buyers can now place bids against active listings and sellers get notified when there's a match within their acceptable transfer window
- Basic next-of-kin consent chain is live; supports up to three tiers of authorized signatories with configurable fallback logic for deceased or unreachable parties
- Performance improvements