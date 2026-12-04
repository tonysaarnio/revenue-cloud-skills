# Usage Negotiation — Reading and Changing Rates, Grants, and Policies

Read this before touching anything usage-related on a line. The governing rule (core rule 12 in `SKILL.md`) holds throughout: **usage negotiation is additive and catalog-neutral.** Every change lands on a line-level shadow record, never on the catalog rate/grant/policy definitions. (Bulk catalog loading via `importCatalogProducts` is a separate, intended catalog write — not negotiation — and is out of scope here.) If a negotiation request can only be satisfied by editing the catalog, say so and stop.

All paths are under `/services/data/v68.0`. Every write goes through Place Sales Transaction (`POST /connect/rev/sales-transaction/actions/place`) with `catalogRatesPref: "Skip"` (the initial `Fetch` already created the records). Every read is a line-scoped `usage-details` GET.

## Read from the line

Every usage read is rooted at a line id. One call returns the line's resources, base and tier rates, grants, policies, **and the catalog values they shadow**:

```
GET /commerce/quotes/line-items/{quoteLineItemId}/usage-details
GET /commerce/sales-orders/line-items/{orderItemId}/usage-details
GET /asset-management/assets/{assetId}/usage-details
```

Query params: `effectiveDate` (date used to select applicable rate-card entries), `optionalFields` (extra custom fields on the rate-card / adjustment objects). In the response, `rate` is the catalog rate and `negotiatedRate` is the override; the tier fields carry the catalog tier and whether a negotiated tier exists. **That is the only place catalog rates come from.**

When you need a record id or a field the API omits, query the four line-level objects directly — always filtered by the line, never as a survey of the catalog:

| Object | Root filter |
|---|---|
| `QuoteLineRateCardEntry` | `WHERE QuoteLineItemId = '0QL...'` |
| `QuoteLineRateAdjustment` | `WHERE QuoteLineRateCardEntryId IN (...)` |
| `QuotLineItmUseRsrcGrant` | `WHERE QuoteLineItemId = '0QL...'` |
| `QuotLineItmUsageRsrcPlcy` | `WHERE QuoteLineItemId = '0QL...'` |

(For an order line use the parallel `OrderItem…` objects filtered by `OrderItemId`.) There is no line-level usage-resource object; resource identity reaches the line through `QuoteLineRateCardEntry.RateCardEntry.UsageResource` and `QuotLineItmUseRsrcGrant.UsageResource`.

**Never query** `RateCard`, `RateCardEntry`, `RateAdjustmentByTier`, `ProductUsageResource`, `ProductUsageGrant`, or `ProductUsageResourcePolicy` as a read root. Traversing to them from a line record for a name or code is fine; querying them as roots to explain a line's pricing is not. Answer from a live call, never from a value you expect or remember.

## Base card versus tier card

A usage product typically has two rate cards: a **Base** card carrying the actual per-unit rate, and a **Tier** card whose own rate is null and which instead owns volume tiers. Both produce a `QuoteLineRateCardEntry` on the line, so a resource generally appears twice — once per card. How many of each a line has is an org fact; read it, do not predict it.

```
QuoteLineItem
├── QuoteLineRateCardEntry (Base card) → NegotiatedRate: flat override
├── QuoteLineRateCardEntry (Tier card) → QuoteLineRateAdjustment: tier overrides
├── QuotLineItmUseRsrcGrant
└── QuotLineItmUsageRsrcPlcy
```

**A flat override goes on the base-card entry. A tiered override goes on the tier-card entry.** Writing tiers against the base-card entry does not error and does not take effect. Tell them apart by reading each entry's catalog rate (traverse to `RateCardEntry.Rate` only for its label and rate): entries whose `RateCardEntry.Rate` is populated are base; null-rate entries are tier. In `usage-details`, a `"base,tier"` pair convention is common — position 0 is base, position 1 is tier.

```
SELECT Id, RateCardEntry.UsageResource.Name, RateCardEntry.RateCard.Name,
       RateCardEntry.RateCard.RateCardType, RateCardEntry.Rate, NegotiatedRate, IsChosenRate
FROM QuoteLineRateCardEntry
WHERE QuoteLineItemId = '0QL...'
ORDER BY RateCardEntry.UsageResource.Name
```

## Comma-pair parsing

Where `usage-details` returns paired identifiers (e.g. a `"base,tier"` rate-card-entry pair, or paired negotiable flags), split on the comma and use the position you need. When a side is empty the field can come back as a literal `","` — never send `","` or an empty segment as an id; treat it as "no record on that side."

## The five edit axes

A usage line can be changed along five independent axes. Each is its own request with its own verification; never derive one from another, and never touch an axis the user did not name. Axes 1 and 2 are ordinary edits handled by the quote/line flow in `SKILL.md`; this file covers axes 3–5.

| Axis | What | Record | Where |
|---|---|---|---|
| 1 | Line commercials — quantity, discount, dates, term | `QuoteLineItem` / `OrderItem` | ordinary line edit (`SKILL.md`) |
| 2 | Header fields — payment terms, etc. | `Quote` / `Order` | ordinary header edit (`SKILL.md`) |
| 3 | Commitment and grant amounts | `QuotLineItmUseRsrcGrant.GrantQuantity` | below |
| 4 | Resource rates and tiers | `QuoteLineRateCardEntry`, `QuoteLineRateAdjustment` | below |
| 5 | Policy governance | `QuotLineItmUsageRsrcPlcy` | below |

Quantity (axis 1) and committed amount (axis 3) are different axes and never substitute for each other.

## Preflight before any write

Before every negotiation write:

1. Read the line's `usage-details` so you are changing real records with real ids, not guessed ones.
2. Identify the exact record the change targets — base-card entry vs tier-card entry (axis 4), the right resource's grant (axis 3), or the right policy slot (axis 5).
3. Build the Place Sales Transaction graph with `catalogRatesPref: "Skip"` and **include the parent `Quote` (or `Order`) as a PATCH record** in the graph even when changing nothing on it — child-only graphs are unreliable (the same graph rule the quote/line writes use). Each child record carries its own id in `attributes.id` and its `referenceId` equal to that id.

Show the proposed change, get an explicit yes, then write. The preview ends the turn.

## Axis 3 — Commitment and grant amounts

The committed amount, or an included allowance, is `QuotLineItmUseRsrcGrant.GrantQuantity` on the resource it applies to. It is **independent of line quantity** — quantity is never a multiplier for it, and changing one must never change the other.

- A **committed amount** ("$1.5M commit", "25,000 tokens") is `GrantQuantity` on the commitment's currency/token/usage resource, on a `GrantType = Commit` grant row. The commitment line itself stays at `Quantity: 1` (an ordinary line field) and is priced from its own `PricebookEntry`.
- An **included grant** ("500 units included", "license with a grant") is `GrantQuantity` on a `GrantType = Grant` row on the anchor's resource.

PATCH the grant record through Place Sales Transaction:

```json
{
  "pricingPref": "System",
  "catalogRatesPref": "Skip",
  "graph": {
    "graphId": "editGrant",
    "records": [
      { "referenceId": "0Q0...", "record": { "attributes": { "type": "Quote", "method": "PATCH", "id": "0Q0..." } } },
      { "referenceId": "<grantId>", "record": {
          "attributes": { "type": "QuotLineItmUseRsrcGrant", "method": "PATCH", "id": "<grantId>" },
          "GrantQuantity": 1500000 } }
    ]
  }
}
```

A granted resource is not a blanket allowance: a product's grant may be zero on some resources and non-zero on others, so "license with a grant" can mean one resource is included and the rest are pay-as-you-go. Read the per-resource grant quantities and name the resources that actually carry an allowance.

**Verify:** re-read `usage-details`; `GrantQuantity` reads back on the intended `GrantType`/resource row, and the other number (line quantity) is unchanged.

## Axis 4 — Rates and tiers

### Flat usage rate

A flat per-unit override is `NegotiatedRate` on the **base-card** `QuoteLineRateCardEntry`. PATCH that entry:

```json
{
  "pricingPref": "System",
  "catalogRatesPref": "Skip",
  "graph": {
    "graphId": "editRate",
    "records": [
      { "referenceId": "0Q0...", "record": { "attributes": { "type": "Quote", "method": "PATCH", "id": "0Q0..." } } },
      { "referenceId": "<baseRceId>", "record": {
          "attributes": { "type": "QuoteLineRateCardEntry", "method": "PATCH", "id": "<baseRceId>" },
          "NegotiatedRate": 8.50 } }
    ]
  }
}
```

Do **not** write `RateCardId`, `RateUnitOfMeasureId`, or `UsageResourceId` — they are derived and will fail the write. A rate's currency is its unit of measure (read `rateUnitOfMeasureName` to label it); there is no `CurrencyIsoCode` on a rate object.

**Verify:** `usage-details` returns a non-null `negotiatedRate` for that resource.

### Tiered rates

Tier overrides are `QuoteLineRateAdjustment` records, children of the **tier-card** rate-card entry. Create one adjustment per tier (POST), or PATCH existing ones:

```json
{
  "pricingPref": "System",
  "catalogRatesPref": "Skip",
  "graph": {
    "graphId": "editTiers",
    "records": [
      { "referenceId": "0Q0...", "record": { "attributes": { "type": "Quote", "method": "PATCH", "id": "0Q0..." } } },
      { "referenceId": "tier1", "record": {
          "attributes": { "type": "QuoteLineRateAdjustment", "method": "POST" },
          "QuoteLineRateCardEntryId": "<tierRceId>",
          "Name": "Tier 1", "AdjustmentType": "Percentage", "AdjustmentValue": 10,
          "LowerBound": 0, "UpperBound": 1000 } }
    ]
  }
}
```

- `AdjustmentType` is a restricted picklist: `Percentage`, `Amount`, or `Override` (not `Percent`). The same values apply on the order side (`OrderItemRateAdjustment`).
- Attach tiers to the **tier-card** entry, never the base-card entry.
- `UpperBound` is **exclusive** — a tier applying up to 999 has an `UpperBound` of 1000. Omit `UpperBound` on the top (open-ended) tier rather than using a sentinel.
- `QuoteLineRateCardEntryId` is set on create only.
- Some resource categories accept only one tier adjustment (e.g. a token-category resource); if a second is rejected, put the discount on the usage-category resource instead and hold the token resource neutral.

**Verify:** every tier written comes back with a non-null negotiated-tier id in `usage-details`.

### Usage rates don't move the totals

Rate and tier changes do not move `Subtotal` or `GrandTotal` — usage bills on consumption, which is not known at quote time. Report the negotiated rates and tiers; do not explain the unchanged totals, and never call a usage rate or discount an "overage" rate or discount.

## Axis 5 — Policy governance

Governing policies are on `QuotLineItmUsageRsrcPlcy` per resource: the policy lookups (overage, commitment, aggregation, rating-frequency) and `DrawdownOrder`. Negotiation **repoints** a line's policy at an **existing** catalog policy — it never edits a policy definition. Resolve the target policy by name from the policy object, then PATCH the line policy record's lookup to that id.

The commitment policy is the most consequential setting on a commitment line: it decides what happens once the committed amount is exhausted (for example, whether a negotiated discount survives into overage or reverts to the standard rate). Always surface the governing commitment policy when presenting a commitment line; its economics are unreadable without it. Policy behavior often isn't in the `usage-details` payload — hydrate it by id with a follow-up read (batch several with `POST /composite`, up to 25 subrequests, `allOrNone: false`).

**Verify:** the line policy points at the intended policy. Flag that rating-time behavior itself is not verifiable at quote time.

## Undoing a negotiation

Because every change is a shadow record, undo is reversible: PATCH `NegotiatedRate` back to null (or DELETE the `QuoteLineRateAdjustment` / reset `GrantQuantity`) through Place Sales Transaction, parent header included. The catalog was never touched, so there is nothing to restore there.

## Verify (after any usage write)

Re-read the line's `usage-details` and confirm:

- The intended value landed (negotiated rate non-null, tier id present, `GrantQuantity` on the right row, policy repointed).
- Each resource appears once — no duplicate rate-card entries (a duplicate means a follow-up call used `catalogRatesPref: "Fetch"` instead of `"Skip"`).
- Untouched resources still return `negotiatedRate: null`.

Report what changed — records, ids, field values — not record counts, and not narration of the steps. If a re-read value differs from what was written, report what actually came back instead of success.

## Common errors

| Symptom | Cause |
|---|---|
| Usage line created but no rate-card entries | `catalogRatesPref` defaulted to `Skip` on create — delete and recreate with `Fetch` (see `SKILL.md`) |
| Rate-card entries doubled | A follow-up call used `catalogRatesPref: "Fetch"` — use `Skip` after the initial fetch |
| A tier override has no effect | It was attached to the base-card entry; attach tiers to the tier-card entry |
| A flat rate override has no effect | It was written on the tier-card entry; flat rate goes on the base-card entry |
| A write with `RateCardId` / `RateUnitOfMeasureId` / `UsageResourceId` fails | Those fields are derived — don't send them |
| A child PATCH has no effect | The parent `Quote`/`Order` PATCH record was omitted from the graph |
| Totals didn't move after a rate change | Expected — usage bills on consumption; don't second-guess it |
