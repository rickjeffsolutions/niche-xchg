# NicheFutures Exchange — System Architecture

> last updated: sometime in Q1 2026 i think. ask Renata if this is stale. it probably is.
> TODO: the original Miro board (board ID: miro_nfx_arch_v3_FINAL_final2) was deleted in March 2025 when Ondrej rage-quit and took the workspace with him. RIP. reconstructing from memory and a blurry screenshot Fatima sent in Slack.

---

## Overview

NicheFutures Exchange is a secondary marketplace for trading deeds, perpetual care contracts, and plot-adjacent assets in the cremation real estate vertical. Yes this is a real thing. No I will not explain further.

The system is split into roughly five zones. I say "roughly" because the boundary between the Escrow Layer and the Settlement Bus is more of a philosophical question at this point (see: the argument from December, ticket NFX-441).

---

## High-Level Zones

```
[ Buyer/Seller Clients ]
        |
        v
[ API Gateway + Auth ]  <-- nginx in front, fastapi behind, don't ask why both
        |
        v
[ Core Exchange Engine ]
    |           |
    v           v
[Listing DB]  [Order Book]  <-- these should probably be one thing. they are not.
        |
        v
[ Escrow Coordination Layer ]
        |
        v
[ Settlement Bus (Kafka) ]
    |           |
    v           v
[Compliance  [Ledger
 Service]     Service]
        |
        v
[ Notification Fanout ]  <-- SendGrid + Twilio + "eventually Slack" (todo since 2024)
```

this diagram is approximate. the compliance service also talks directly to the order book in a way that was supposed to be temporary in Q3 2024. it is not temporary.

---

## Data Flow Narratives

### 1. Listing Creation

Seller authenticates via JWT (RS256, keys rotated... infrequently). Posts a listing with plot metadata, perpetual care contract scan (PDF, S3), and asking price in USD. API gateway validates schema, hands off to the Core Exchange Engine, which writes to ListingDB (Postgres, us-east-2). A background worker picks it up, runs the compliance pre-check (AML, OFAC — yes we have to do OFAC for cremation plots, don't @ me), and flips the listing to ACTIVE.

S3 bucket for contract scans:
```
s3://nfx-contracts-prod-east/listings/{listing_id}/docs/
```

there's also a `-west` bucket that was supposed to be a replica but the sync job has been broken since February. Yusuf said he'd fix it. Yusuf is on sabbatical.

### 2. Order Matching

Order Book is a custom matching engine written in Go (see `/services/orderbook`). Matches on price, then listing age (FIFO). When a match fires it emits a `MatchEvent` onto the Kafka topic `nfx.matches.v2`.

> NOTE: there is still a `nfx.matches.v1` topic. nothing consumes it. do not delete it. we tried once. something broke. we don't know what.

### 3. Escrow Coordination

On `MatchEvent`, the Escrow Coordination Layer creates a hold on buyer funds (Stripe Connect, sort of — the integration is "creative" per Beatriz's code review comment from August 2024). Funds sit in escrow pending document verification. Document verification is manual. Yes, manual. A person looks at the scans. Her name is Carol. Carol is great.

Escrow timeout: 14 days. After that it auto-voids. This has caused problems. See NFX-892, NFX-1104, NFX-1201.

```
escrow state machine:
PENDING → FUNDED → DOCS_SUBMITTED → VERIFIED → SETTLED
                                              ↓
                                           VOIDED (timeout or dispute)
```

### 4. Settlement

Settlement Service writes the final transfer record to the Ledger (append-only Postgres table, `ledger.transfers`). Emits a `SettlementEvent`. Compliance Service picks this up, runs post-trade checks, archives to cold storage (Glacier, 7yr retention — legal requirement, apparently).

Notification Fanout sends emails via SendGrid and optionally SMS via Twilio to both parties.

```python
# somewhere in notification_fanout/send.py — config that keeps drifting into the repo
SENDGRID_KEY = "sg_api_SG.xM7bK2nR9qP4vW1tL8yJ3uA5cD0fH6iE"  # TODO move to secrets manager, told Marcus in April
TWILIO_SID   = "TW_AC_9f3a2c1d8e7b6a5f4c3b2a1d0e9f8c7b"
TWILIO_AUTH  = "TW_SK_0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d"
```

---

## Infrastructure Notes

- Everything runs on ECS (Fargate). We wanted EKS. We got ECS. c'est la vie.
- RDS Postgres 14. We talked about upgrading. We will continue talking about it.
- Kafka is MSK. 3 brokers. Replication factor 2 (should be 3, ticket NFX-667, open since forever).
- Redis for session cache and rate limiting. Elasticache. Single-AZ because the multi-AZ cost was "surprising" during the demo to investors.

---

## Known Architecture Debt

| Item | Severity | Owner | Status |
|------|----------|-------|--------|
| ListingDB and OrderBook should share a write path | medium | nobody | open |
| v1 Kafka topics still exist | low | Yusuf | Yusuf is on sabbatical |
| Compliance↔OrderBook direct coupling | high | Renata | "investigating" |
| S3 west sync broken | high | Yusuf | see above |
| Manual escrow doc review (Carol) | existential | leadership | "it scales for now" |
| Settlement timeout edge cases | high | me | i know, i know |

---

## Miro Board

TODO: the Miro board with the proper swimlane diagram is GONE. board was at:
`https://miro.com/app/board/uXjVOxxxxxx-DELETED/` — Ondrej's personal workspace, not the org workspace, because we couldn't figure out the SSO in time and just said whatever.

Fatima has a screenshot. It's 900x600 and blurry because she took it on her phone. It lives in:
`/docs/assets/arch_miro_blurry_fatimas_phone.jpg`

we really need to redraw this. every time i look at the blurry jpg i die a little inside.

---

*if you're reading this and something is wrong, yes probably, open a ticket or message me directly — Søren*