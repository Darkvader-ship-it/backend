# 0004 — Discounts reach the chain as on-chain promo codes

**Status:** Proposed

## Context

`purchase_primary` charges the organizer's configured tier price. The
contract looks the price up itself from `set_tier_price`; the buyer does not
supply the amount. That is deliberate (issue #127): if the transaction carried
a caller-supplied price, any buyer could build and submit their own envelope
for a cheaper amount and the contract would have no way to tell it apart from
a legitimate purchase.

Promo codes currently live only in Postgres. `PromoCodesService.validate`
computes a `discountedPrice` for the public preview endpoint, and
`TicketsService` calls it at build and confirm time, but
`buildPurchaseTx` then builds exactly the same `purchase_primary` call as an
undiscounted purchase. The buyer is charged the full tier price. On the
purchase path the code currently acts only as an access gate for hidden
ticket types and as a row in `PromoCodeRedemption` once the chain confirms.
The preview endpoint and `docs/ARCHITECTURE.md` both imply the discounted
price reaches the payment; it does not.

The discount cannot be made real in the backend alone:

- **Let the API pass the price to the contract.** Any client can skip the API
  and submit a signed call with an arbitrary price. Underpayment becomes a
  one-line exploit.
- **Have the backend sign a discount voucher.** This gives the API a hot key
  that can authorise reduced payments. It contradicts
  [ADR-0001](0001-non-custodial-wallet-signature.md)'s rule that the backend
  signs nothing, and its compromise is a direct revenue loss for every
  organizer until the key is rotated and codes are reissued.
- **Charge full price on-chain and refund the difference off-chain.** The
  buyer needs the organizer (or platform) to honour an IOU, the discount is
  no longer atomic with the purchase, and the ticket's on-chain
  `original_price` remains the full price, which is the number refunds, resale
  caps and royalties are calculated from. It also means the platform or
  organizer fronts money for every discounted sale.

[ADR-0002](0002-postgres-as-cache-of-chain-state.md) already puts the price
paid on the chain side of the line. The discount has to be verifiable by the
contract that actually moves the tokens.

## Decision

**Promo codes are registered on the ticketing contract by the organizer and
redeemed inside `purchase_primary`; the contract computes and charges the
discounted price itself. Postgres mirrors chain state for previews and
listing and is never the authority on whether a discount applies.**

Concretely:

- **On-chain registry.** A per-event registry holds each code's
  `code_hash` (a hash of the trimmed, upper-cased code — not the plaintext),
  discount type (`PERCENT` in basis points `1..10000`, or `FIXED` in the
  settlement token's smallest unit), optional `max_redemptions`, optional
  `expires_at` (ledger time), and an `active` flag. Organizers register and
  revoke codes with an organizer-signed transaction using the existing
  non-custodial build/confirm shape, as `create_event` already does.
- **Purchase path.** `purchase_primary` accepts an optional promo code
  preimage. The contract hashes it, looks it up for the event, checks that it
  is active, unexpired, under its redemption cap, and not already used by
  this buyer, then computes the discounted amount from its own `tier_price`:
  `floor(price * bps / 10000)` for `PERCENT`, and `max(price - value, 0)` for
  `FIXED` (a fixed discount larger than the price produces a free ticket, not
  a negative charge). It charges that amount, splits platform fee / escrow /
  organizer proceeds exactly as today, and mints the ticket. With no code it
  charges the full tier price as before. An invalid, inactive, expired,
  exhausted or reused code fails the call with a distinct error; it never
  silently falls back to charging full price.
- **Redemption is on-chain.** The aggregate redemption count, the
  per-`(event, code_hash, buyer)` once-per-user marker, and the ticket mint
  are written in the same contract invocation, so concurrent buyers racing
  for the last redemption cannot both succeed and a failed payment cannot
  burn a use. Registration, revocation and redemption emit contract events.
- **`original_price` is the discounted amount actually paid.** It is the
  number `refund_primary`, the resale cap
  (`original_price * max_resale_multiplier_bps / 10000`), royalties and the
  platform fee are based on. A discounted ticket therefore cannot be resold
  or refunded as if it had been bought at face value.
- **Backend becomes a mirror.** `PromoCode` and `PromoCodeRedemption` remain
  for fast previews, listing, hidden-tier gating and UX, but a code is
  `PENDING` until its organizer-signed registration is confirmed on-chain.
  Confirm paths re-validate against the mirror for early errors, build the
  unsigned transaction carrying the code, and update the mirror only after
  the chain succeeds; an indexer or reconciliation pass repairs missed
  updates, as with the ticket mirror. Existing off-chain promo rows are not
  honoured for pricing until an organizer registers them on-chain.
- **No new signing key.** The backend still only builds unsigned envelopes
  for the organizer (registration/revocation) or buyer (purchase) to sign.
  `PLATFORM_SIGNER_SECRET` stays read-only under
  [ADR-0001](0001-non-custodial-wallet-signature.md) and
  `docs/NON_CUSTODIAL.md`.

## Consequences

- Creating or revoking a promo code becomes a two-step flow that needs an
  organizer wallet signature, like publishing an event. Dashboard tooling
  must show `PENDING` codes and let an organizer confirm or discard them.
  Organization membership stays an API rule; the contract only knows the
  organizer address.
- The contract grows storage (registry entries, per-user redemption markers),
  error variants and events, and with them an audit surface: hash
  normalization and preimage length limits, expiry against ledger time,
  redemption atomicity, arithmetic bounds, fixed-discount flooring at zero,
  and fee/proceeds math on the discounted amount.
- A discounted ticket has a lower resale ceiling, refund amount and royalty
  base than a full-price ticket. If the product wants resale caps based on
  face value instead of price paid, that needs a separate `face_price` field
  — a deliberate pricing decision, not a side effect of this one.
- Unredeemed codes stay hashed in contract storage, but the plaintext is in
  the transaction calldata when a buyer redeems it and is public forever
  after. Codes are bearer tokens with a redemption cap and expiry, not
  secrets. A code is scoped to one event.
- Promo codes apply to primary sales only. They do not reprice resale
  listings, which are owner-set within the (now lower) cap.
- The Postgres mirror can lag behind chain state, so a preview may show a
  discount that chain will reject. Build simulation catches most of it and
  confirm fails atomically without charging; no partial purchase is recorded.
- Active codes in Postgres need a migration path: an organizer-signed
  registration per code before it can discount again. Until then the code
  remains usable only as a hidden-tier gate, not as a price reduction.

## Revisit if

- Organizers cannot practically sign code registrations (for example, staff
  without the organizer wallet need to create codes day to day). Then consider
  an organizer-authorised on-chain delegate or a bounded discount budget; any
  backend-held signing authority is a new trust assumption that needs its own
  ADR and an amendment to [ADR-0001](0001-non-custodial-wallet-signature.md).
- Promo rules outgrow a small on-chain registry (per-user targeting, bundles,
  complex eligibility) and signed vouchers become necessary. That must cover
  key custody, rotation, spend caps and revocation explicitly.
- The contract gains a generic pricing or fee model that changes what
  `original_price`, refunds or resale caps are based on; the arithmetic in
  this ADR would need to be restated.
