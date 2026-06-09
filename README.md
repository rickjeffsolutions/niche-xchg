# NicheFutures Exchange
> The secondary market for cremation real estate that your estate lawyer doesn't know exists yet but absolutely should

Urban columbarium niches are selling for $50,000 in Hong Kong with zero price discovery, no title registry, and no standard transfer workflow. NicheFutures fixes all three. It runs a regulated secondary market for columbarium niche rights, mausoleum crypt transfers, and pre-need funeral property — with built-in escrow, next-of-kin consent chains, and cemetery operator approval routing baked in from day one.

## Features
- Real-time niche valuation engine with comparable sales across 47 metropolitan markets
- Escrow and fund release tied to operator approval state machine — money moves when paperwork clears, not before
- Next-of-kin consent chain routing with configurable depth and jurisdiction-aware fallback rules
- Native integration with cemetery operator management platforms for automated approval handoffs
- Full title transfer audit trail with cryptographic receipt generation. Immutable.

## Supported Integrations
Stripe, DocuSign, Salesforce, CemeteryPro, NicheLedger API, TitleVault, Plaid, DeathCare360, SendGrid, TrustChain Registry, AWS GovCloud, FuneralTech Connect

## Architecture
NicheFutures is built on a microservices backbone with each domain — escrow, consent routing, operator approval, title registry — running as an isolated service behind an internal gRPC mesh. MongoDB handles all transaction state and escrow ledger records because the document model maps cleanly onto the deeply nested consent chain schema and I'm not retrofitting a relational schema onto something this complex. Title records are cached aggressively in Redis for sub-100ms lookup across the registry. Everything is containerized, everything is versioned, and the consent chain engine is the single most carefully tested piece of code I have ever written.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.