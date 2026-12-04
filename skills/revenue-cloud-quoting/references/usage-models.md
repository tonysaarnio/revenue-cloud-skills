# Usage Models — Resolving What the User Asked For

Read this before building a line for a usage product. Choosing the wrong model produces a line that looks fine and behaves nothing like what was asked for. This file is about **recognizing the model and placing the facts correctly**; the create/add of the line itself uses the ordinary quote/line flow in `SKILL.md`, and `usage-negotiation.md` handles the rate/grant/policy writes afterward.

`Product2.UsageModelType` is the discriminator. A **null** value means a plain subscription — no rates, no grants, none of the usage handling applies; treat it as an ordinary line (`SKILL.md`).

## Supported usage models

| `UsageModelType` | What it is | Grant row | Line policy |
|---|---|---|---|
| `Anchor` | The consumable subscription. Usage is recorded against an anchor | `GrantType = Grant` — the included allowance | Rating-frequency policy; also takes aggregation and overage |
| `Commit` | Discounts the **anchor's** rate. Carries no allowance of its own | `GrantType = Commit` — the committed amount | Commitment policy only |
| `CommitmentQuantity` | A commitment expressed in consumption units (e.g. CPU minutes, TB) | `GrantType = Commit` | Commitment policy only |
| `CommitmentSpend` | A commitment expressed in money, through a currency-category resource | `GrantType = Commit` on the currency resource | Commitment policy only |

A `Commit` line **has no base rates of its own** — its value is in percentage tier adjustments against the **anchor** line it discounts. When reading a commitment's economics, read the anchor line's `usage-details`, not the commitment line's and not the catalog.

A fifth value, **`Pack`**, is out of scope — see the end of this file.

## Does the request ask for a usage product at all?

Many requests add no usage line. Creating or naming a quote, editing a plain line, converting to an order — none of that is usage work; handle it with the ordinary flow in `SKILL.md`. A usage product is being requested only when there is an **instruction to add one** ("add", "include", "quote", "with", or a bare usage product name presented as a line), usually alongside a quantity or an amount.

**A word inside a record name is not an instruction.** Words like *commit, commitment, minimum, usage, token* are ordinary English and appear in deal names. Treat a phrase as a name (not a product instruction) when it follows "call it / name it / titled", is quoted, or ends in a deal word (Deal, Quote, Agreement, Renewal). The test: strip the name out of the request and see whether a product is still being asked for. "Create a quote called Acme Minimum Commit Deal" has no product in it once the name is removed.

## Three independent facts

Once a usage product **is** requested, a request carries up to three independent facts. Extract all three; never let one overwrite another.

| The user says | It means | Where it lands | How |
|---|---|---|---|
| A product name as a line — "add [anchor product]" | The **anchor** line | `Product2` on the line | ordinary line create/add (`SKILL.md`) |
| "add a commit / minimum spend" | **Add a second line** for a commitment product | a second line | ordinary line create/add (`SKILL.md`) |
| "1,000 seats / licenses / users", "quantity 250" | **Line quantity** | `QuoteLineItem.Quantity` | ordinary line field (`SKILL.md`) |
| "$1.5M", "25,000 tokens" attached to a commit | The **committed amount** | `QuotLineItmUseRsrcGrant.GrantQuantity` | usage grant write (`usage-negotiation.md`) |
| "included", "N units included" (no commit) | An **included grant** | `GrantQuantity` on a `GrantType = Grant` row | usage grant write (`usage-negotiation.md`) |

So *"add a $1.5M minimum commit for [anchor], 1,000 seats"* resolves to: an anchor line at `Quantity: 1000`, plus a `CommitmentSpend` line at `Quantity: 1`, with `GrantQuantity: 1500000` on that commitment line's currency resource. Three facts, three places, no question needed.

## Anchor and commitment

- **An instruction to commit adds the commitment product as an additional line** — never a modification of the anchor, never a substitution for it.
- **"Anchor" exists only relative to a commitment line.** If the request names a product alongside a commit instruction, that product is the anchor. If it names none, add only the commitment — never ask which anchor, and never invent one.
- A commitment product **named outright** is simply that product on one line — nothing to find, nothing to pair.
- Add only the products the request names. A quote holding a single commitment line is correct when that is what was asked for. No companion anchors, no inferred second lines.

## Grant versus commitment — same object, different meaning

Both live on `QuotLineItmUseRsrcGrant` with a `GrantQuantity`, distinguished by `GrantType` (a restricted picklist, `Grant` or `Commit`):

- `GrantType = Grant` — an included allowance on an anchor resource.
- `GrantType = Commit` — a committed amount on a commitment resource.

Stating a committed amount sets `GrantQuantity` on the commitment's currency/token/usage resource; the commitment line's own `Quantity` stays at 1. Seat/license counts never appear here — they are ordinary line quantity on the anchor (`QuoteLineItem.Quantity`, set in the quote/line flow, not here). Changing one must never change the other.

## Usage resources

A resource's category determines how it's denominated:

| Category | Meaning |
|---|---|
| `Usage` | A physical consumption unit (e.g. CPU minutes, storage TB, data-transfer GB) |
| `Token` | An intermediate currency that consumption converts into before money |
| `Currency` | A money wallet, used by a `CommitmentSpend` commitment |

A token-backed resource produces two-step rating: consumption converts to tokens at the resource's rate, then tokens convert to money at the token resource's rate. Read both rates from the line; neither factor is predictable from a name. A rate's currency **is** its unit of measure — read `rateUnitOfMeasureName` to label it; there is no `CurrencyIsoCode` on a rate object.

A line's resources come from the **line**, not the product definition: create the line with `catalogRatesPref: "Fetch"` (see the usage-line note in `SKILL.md`), then read `usage-details` (see `usage-negotiation.md`).

## Commitment policy matters

For a commitment line, the governing commitment policy decides what happens once the committed amount is exhausted — for example, whether a negotiated discount survives into overage or the rate reverts to the standard anchor rate. Two commitment products that look identical can differ only by this policy, and on identical consumption that difference is exactly the discount the customer keeps or forfeits. Always surface the governing commitment policy when presenting a commitment line. It is readable and negotiable per line (axis 5, `usage-negotiation.md`), never in the catalog.

## Scope — quote and order time only

Usage handling covers **placing usage products on a quote or order and negotiating their usage economics**. Everything downstream of order activation — asset provisioning, entitlement setup, usage ingestion, and rating — is out of scope. Do not comment on post-activation or rating-time behavior. All the supported commitment models quote, price, and negotiate normally; report the line you built and stop there. (Order activation and assetization themselves are the ordinary order operations in `SKILL.md` and `references/orders-and-assets.md`.)

## Known limitations (state when relevant)

- A granted resource is not a blanket allowance: grants can be zero on some of a product's resources. Read per-resource grant quantities and name the resources that actually carry an allowance.
- Some resource categories accept only one tier adjustment (e.g. a token-category resource); put the discount on a usage-category resource and hold the token resource neutral.
- A commitment policy is a design-time switch with no runtime snapshot, which is why axis 5 negotiates at the line, never in the catalog — changing a catalog policy would alter every deal on that product that later re-rates.

## Packs are out of scope

`Pack` products (which top up an anchor's allowance) are **not supported by this skill's usage handling**. The reason is structural, not effort: a Pack binds to a target that resolves at activation to the anchor **asset**, which does not exist until the anchor is activated — so a Pack can't be quoted alongside its own anchor on a new-business quote, and it can't be sold standalone. Quote `usage-details` also does not return binding-target rates; those need the binding-object usage-details endpoint. If a user asks for a pack, top-up, or add-on allowance, say it is not supported here and why, and stop. Do not improvise a binding target or substitute a Pack into an anchor line.
