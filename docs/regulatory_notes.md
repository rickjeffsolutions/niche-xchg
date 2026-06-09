# Regulatory Notes — Cemetery Property Transfers
### NicheFutures Exchange // internal working doc, do not share with investors yet

**Last updated:** sometime in May? I keep forgetting to update this. June now I guess.
**Owner:** me (Renata) — ask before editing, Tobi you especially

---

## Status of this document

Half of this is pulled from a Reddit thread (r/estateplanning, user `probate_pete_actual`, post from 2022 — marked where applicable). Pete seemed legit, claimed to be a paralegal in Phoenix. Some of this I verified. Some I absolutely did not. Treat accordingly.

Legal review budget: $0 until Series A. Béa said she'd ask her cousin who passed the bar in 2019 but I haven't heard back. Ticket: NXCHG-114, open since February.

---

## General Framework

Cemetery property is weird. It's not real property in the classical sense in most U.S. jurisdictions — you're buying a "right of interment" which is closer to a license than fee simple ownership. This matters enormously for transfer mechanics. You can't just deed it like a house.

Key distinction most people miss:
- **Lot ownership** = the physical land (usually still held by the cemetery corporation or a trust)
- **Right of interment** = what you actually own (transferable in most states, but with restrictions)
- **Perpetual care fund contributions** = sunk cost, typically non-refundable and does NOT transfer with the right

This is the part that will trip up our escrow logic. See NXCHG-88.

---

## U.S. Jurisdictions

### California

*[verified — pulled from CA Health & Safety Code §8175 et seq., cross-referenced with an actual attorney response on Avvo from 2021, username FuneralLawyer_NotABot]*

- Cemetery property transfers require written consent from the cemetery authority in most cases
- Resale IS permitted but many cemetery deeds contain right-of-first-refusal clauses for the cemetery itself
- The cemetery can charge a "transfer fee" — no statutory cap that I can find, ranges from $50 to like $450 in practice (source: me calling 6 cemeteries last November)
- Perpetual care: mandatory fund, 15% of purchase price on original sale. None of this comes back to you on resale. Zero. Nada. Rien.
- Pet cemeteries operate under completely different rules, don't even start with me on this

**Action item:** We need to auto-flag CA listings for right-of-first-refusal language. Does our intake form capture this? @Tobi check the schema, I think we're losing this field somewhere.

### Texas

*[source: Reddit / probate_pete_actual — "probably accurate"]*

Pete said Texas is surprisingly seller-friendly. Cemetery deeds often DO convey fee simple interest in the subsurface rights even if the surface is licensed. I have not verified this. Sounds too good to be true. It would make TX our easiest market if accurate.

- Transfer mechanism: standard deed plus written notice to cemetery authority within 30 days
- No right of first refusal in most cases per Pete
- Transfer fee: "usually under $100" — again, Pete

**TODO: get actual TX statute cite before we put this in the prospectus. Sergei was going to look into this but that was March and I haven't asked him since the thing with the Denver office.**

### New York

Oh god. Okay.

- New York Cemetery Board (within the DOS) has oversight jurisdiction
- Not-for-profit cemetery corporations dominate the state — they operate under a completely separate legal regime (N-PCL Article 15)
- Transfer requires: written consent of cemetery, recording in cemetery's own internal registry (NOT county recording), and potentially DOS notification for transfers above a threshold I cannot find documented anywhere

The county recording thing is what breaks our current flow. We were assuming standard deed recordation. We need to rethink the NY transaction pipeline entirely.

*très chiant* — this whole jurisdiction makes me want to cancel NY launch

**NXCHG-201: NY transaction flow rework — blocked on legal clarity, target Q3 but honestly who knows**

### Florida

*[partial Reddit / partial my own research — mixed, labeled inline]*

- FL Statute ch. 497 governs. Read it. It's actually readable for a statute. [me]
- Cemetery companies must be licensed by FL Dept of Financial Services [me, verified]
- Right of interment is personal property under FL law — this is GOOD for us, personal property transfer is easier [Reddit/Pete]
- However: many FL cemetery deeds include reverter clauses if property is "abandoned" (defined variably) — this is the nightmare scenario for listings that have been sitting [me, verified via actual deed review, 3 sample deeds from Osceola County]

Honestly FL might be our best launch state. Warm weather, high retiree population, large existing cemetery infrastructure, relatively clean transfer law.

### Illinois

Don't know enough. Wikipedia level only. Punting to after launch.

---

## International (very rough)

### UK

*[I spent 45 minutes on this at 1am, take with a grain of salt]*

"Exclusive right of burial" is the product. It's a license. It expires — typically 25-75 years on original grant, renewable. This makes secondary market completely different because you're selling a depreciating time-limited asset. Interesting but complicates our pricing model significantly.

Church of England churchyards vs. local authority cemeteries vs. private — three completely different regimes. The CoE one involves faculty jurisdiction and I'm not touching that with a ten-foot pole for v1.

**Germany:** Liegezeit (rest period) means you literally cannot disturb a grave for 15-25 years after interment. What are we even selling then. Putting this on the backburner. Thorsten (investor, Berlin) keeps asking about DACH expansion and I keep changing the subject.

**Japan:** 墓地 rights are complex and family-based in ways that don't map cleanly to individual tradeable assets. Someone with actual expertise needs to look at this. Not me at 2am.

---

## Open Questions / Things I Keep Forgetting

1. What happens to an active listing when the original interment-rights holder dies? Like, they listed it, then died before it sold. Is the listing an estate asset? Probably yes but the mechanics are unclear.

2. Religious cemetery transfers (Catholic, Jewish perpetual care cemeteries especially) — many have canonical or organizational restrictions that are completely outside civil law. We need a flag for this. Currently we don't have one.

3. The "body still in it" edge case. Legally: can you sell a lot with an existing interment? In most jurisdictions yes, with restrictions. But our UX completely doesn't handle this. We show "available" vs "unavailable." There's a whole middle state.

4. Tobi asked about crypto settlement for transactions. I told him we'd look at it. I lied. Someone look at it.

5. NXCHG-88: escrow logic for perpetual care contribution adjustments — still open, still blocking payment flow

---

## Sources I Actually Trust

- CA Health & Safety Code (legislature.ca.gov, readable, up to date)
- FL Statute ch. 497 (as noted above)
- ICCFA (International Cemetery, Cremation and Funeral Association) has some good transfer guides, paywalled of course
- Ambrosino & Walsh LLP had a good blog post on NY cemetery law from 2020, link: *somewhere in my bookmarks I can't find*
- **Do NOT cite the Forbes article on cemetery investing from 2023.** It's wrong about the perpetual care fund treatment in at least 3 states. I emailed them. No response.

---

## Notes from Béa's cousin (received 2024-09-12, finally)

Short call, she mostly practices immigration law now so take this with salt:

> "The right of interment is almost always characterized as personal property in modern jurisprudence, which gives you flexibility. The hard part is the cemetery's contractual consent rights — you're not just dealing with property law, you're dealing with whatever the original purchaser agreed to in their deed contract. Those are incredibly non-standard."

This tracks with everything I've found. The deed contract variance is our nightmare. Every cemetery does it differently. This is why we need document intake and parsing before we can scale. NXCHG-155.

---

*document status: living mess. do not finalize. do not share externally. Sergei if you're reading this I still need that TX research.*