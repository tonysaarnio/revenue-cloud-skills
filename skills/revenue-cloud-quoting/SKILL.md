---
name: revenue-cloud-quoting
description: Create, edit, reprice, approve, and convert Salesforce Revenue Cloud quotes and orders using Headless 360 (the Place Sales Transaction family) and direct Salesforce REST calls, with no revenue-cloud MCP. Covers quote and line create/update/delete, repricing, ramped quotes with groups and segments, quote-to-order, order activation, assetization, approval submit/review/recall, asset amend/renew/cancel, catalog product import, and SOQL/search lookups. Also handles usage and consumption products on a quote or order: fetching catalog rates onto a usage line, and negotiating usage rates, tiers, grants, and commitment amounts. Use this skill whenever the user mentions Revenue Cloud, RCA, a quote or quote lines, sales transaction, place or reprice, ramp deals, createOrdersFromQuote, activating an order, amending/renewing/cancelling assets, quote approvals, or usage rates, tiers, grants, commits, or usage policies, even if they never name the API.
---

# Revenue Cloud Quoting

Every Revenue Cloud task in this skill runs through one of two endpoint families. There is no `revenue-cloud` MCP dependency.

1. **Headless Place family**: `/connect/rev/sales-transaction/actions/place` and `/clone`. This handles all quote, order, and line create, update, delete, and reprice work, plus ramp edits.
2. **Direct REST**: standard invocable actions (`/actions/standard/*`), asset Connect APIs (`/connect/revenue-management/assets/actions/*`), PCM (`/connect/pcm/*`), and sObject, query, and search REST.

Each call is a plain request (`METHOD path` plus a JSON body) issued through the Headless MCP: reads through its read-only dispatch, writes through its general dispatch. Nothing in this flow is a command-line, package, or build step.

Endpoints and schemas were confirmed on a Revenue Cloud org at **API v68.0**. Base path for every request:

```
/services/data/v68.0
```

## Conventions

- IDs in the reference examples are placeholders keyed by prefix: Account `001…`, Pricebook `01s…`, Product2 `01t…`, PricebookEntry `01u…`, Quote `0Q0…`, QuoteLineItem `0QL…`, Order `801…`, Asset `02i…`, ApprovalWorkItem `9jR…`, ApprovalSubmission `9iP…`. Resolve every real ID against the connected org at runtime. Never reuse an ID from an example.
- A Place response carries `salesTransactionId` (the Quote or Order Id) and `isSuccess`.
- A standard-action response is an array of `{ "isSuccess", "outputValues", "errors" }`. Check each element.
- HTTP 200 does not mean the business operation worked. Always read `isSuccess` and the error payload.

## Routing: which call does the task need

The "RevCloud tool" column is kept so routing can be updated as RevCloud Tools are added to HeadlessMCP.

| RevCloud tool | Replacement | Method and path | Details |
|---|---|---|---|
| `createSalesTransaction`, `addLines` | Headless Place (POST graph) | POST `/connect/rev/sales-transaction/actions/place` | `references/place-quotes-and-lines.md` |
| `updateLines` | Headless Place (PATCH graph) | same | `references/place-quotes-and-lines.md` |
| `deleteLines` | Headless Place (DELETE graph) | same | `references/place-quotes-and-lines.md` |
| `repriceSalesTransaction` | Headless Place with `pricingPref: "Force"` | same | `references/place-quotes-and-lines.md` |
| Ramped quotes, groups, segments | Place `groupRampAction` plus `clone` | same, and `/clone` | `references/ramped-quotes.md` |
| `createOrdersFromQuote` | Standard action | POST `/actions/standard/createOrdersFromQuote` | `references/orders-and-assets.md` |
| `activateOrder` | sObject PATCH or standard action | PATCH `/sobjects/Order/{id}` or POST `/actions/standard/activateOrderAction` | `references/orders-and-assets.md` |
| `orderToAsset` | Standard action | POST `/actions/standard/createOrUpdateAssetFromOrder` | `references/orders-and-assets.md` |
| `amendAssets`, `renewAssets`, `cancelAssets` | Connect API or `initiate*` action | POST `/connect/revenue-management/assets/actions/{amend,renew,cancel}` | `references/orders-and-assets.md` |
| `submitForApproval` | Standard `submit` action | POST `/actions/standard/submit` | `references/approvals.md` |
| `reviewApprovalWorkItem` | Standard action | POST `/actions/standard/reviewApprovalWorkItem` | `references/approvals.md` |
| `recallApprovalSubmission` | Standard action | POST `/actions/standard/recallApprovalSubmission` | `references/approvals.md` |
| `importCatalogProducts` | sObject Collections, then PCM reindex | POST `/composite/sobjects`, then `/connect/pcm/index/deploy` | `references/catalog-and-lookup.md` |
| `soqlQuery` | Query REST | GET `/query/?q=<SOQL>` | `references/catalog-and-lookup.md` |
| `searchRecords` | Search REST or PCM Products List | GET `/parameterizedSearch/` or POST `/connect/pcm/products` | `references/catalog-and-lookup.md` |
| Resolve a usage product's model (anchor, commit, grant) | — (read-first) | — | `references/usage-models.md` |
| Read a usage line's rates/tiers/grants/policies | Usage detail GET | GET `/commerce/quotes/line-items/{id}/usage-details` | `references/usage-negotiation.md` |
| Negotiate usage rates, tiers, grants, commit amounts, policies | Headless Place (PATCH graph) with `catalogRatesPref: "Skip"` | POST `/connect/rev/sales-transaction/actions/place` | `references/usage-negotiation.md` |

Read the matching reference file before building a request. The payload shapes are exact.

## Usage and consumption products

A line whose `Product2.UsageModelType` is non-null is a **usage product** (pay-as-you-go, metered, or a commitment). A quote or order can mix usage and ordinary lines freely — the create, line edits, reprice, quote-to-order, activation, assets, and approvals above apply to both. Usage products add three things on top, and only when a line is a usage product:

1. **Fetching rates onto the line.** On the Place call that creates or adds a usage line, set `catalogRatesPref: "Fetch"`. It populates the line's rate-card entries, grants, and policy children from the catalog. The default is `Skip`, which creates a usage line with no rates, no grants, no policies, and no error — there is no backfill, so the fix is to delete and recreate. Use `Skip` on every follow-up call; re-fetching duplicates the rate-card entries. `catalogRatesPref` is honored only when Usage-Based Selling is enabled.
2. **Reading usage detail.** Every usage read is rooted at a line id: `GET /commerce/quotes/line-items/{id}/usage-details` (and the `/commerce/sales-orders/line-items/{id}/` and `/asset-management/assets/{id}/` variants). It returns resources, base and tier rates, grants, policies, and the catalog values they shadow. Never survey the catalog rate model to explain a line.
3. **Negotiating usage economics.** Rates, tiers, grants, commitment amounts, and governing policies are changed **additively, on quote-line shadow records** (`QuoteLineRateCardEntry`, `QuoteLineRateAdjustment`, `QuotLineItmUseRsrcGrant`, `QuotLineItmUsageRsrcPlcy`) — never by editing the catalog.

When the request is about which usage model a product is (anchor vs commitment, grant vs committed amount), read `references/usage-models.md` first. When it is about viewing or changing usage rates, tiers, grants, commit amounts, or policies, read `references/usage-negotiation.md`. For an ordinary (non-usage) line, ignore all of this — `UsageModelType` is null and none of it applies.

## Core rules

These apply across every task. The reasons are included so you can handle cases the examples do not cover.

1. **Use Place for every quote, order, and line mutation.** It is the only path that sets `BillingFrequency` and `BillingTreatmentId`, so it handles term-defined products natively. Do not write quotes or lines through `/sobjects`.
2. **Use `QuoteAccountId`, not `AccountId`,** on a Quote record.
3. **Declare the operation on each record** with `attributes.method` (`POST`, `PATCH`, or `DELETE`). PATCH and DELETE records carry the target Id in `attributes.id`, use that same Id as `referenceId`, and every PATCH or DELETE graph includes the parent Quote as a PATCH record. Without these the call fails with "No quote found in the record list" or "Can't find the id attribute in the header".
4. **Reprice by sending the header.** There is no reprice endpoint. A PATCH graph with `pricingPref: "System"` auto-reprices the lines it touches. For a full recalculation of every line even when nothing changed, PATCH the Quote header with `pricingPref: "Force"`.
5. **Do not retry a failed Place blindly.** On `isSuccess: false` the header is still committed. Read the returned `salesTransactionId` and `errorResponse`, query what actually landed, then repair with a targeted PATCH or DELETE. Re-running a create graph produces duplicate lines.
6. **Poll before chaining.** After a Place call, read `Quote.CalculationStatus` with SOQL and wait for it to settle before the next dependent call or before reporting totals. A priced quote settles at `CompletedWithPricing`.
7. **Do only what was asked.** Creating a quote does not create an order. Creating an order does not activate it. Run the later stages only when the user asks for them.
8. **Confirm before irreversible steps.** An activated order cannot be deleted, and activation auto-generates the BillingSchedule and Asset. State what will happen and get an explicit go-ahead before activating.
9. **Usage-based products cannot be ramped.** Confirm the product is not usage-based before any ramp work.
10. **Check preconditions that fail silently or late.** Activation needs the order shipping address set first. A ramped quote needs a non-null `SegmentType` on every ramped line before it becomes an order. Both are covered in their reference files.
11. **Fetch rates for usage lines; never edit the catalog to negotiate.** When a line is a usage product (`Product2.UsageModelType` non-null), the Place call that creates or adds it must set `catalogRatesPref: "Fetch"` — the default `Skip` yields a usage line with no rates, grants, or policies and no error. See `references/usage-models.md` and `references/usage-negotiation.md`. For ordinary (non-usage) lines this does not apply.
12. **Usage negotiation is additive and catalog-neutral.** Negotiating a usage line's rates, tiers, grants, commitment amounts, or policies changes only the line's own shadow records (`QuoteLineRateCardEntry`, `QuoteLineRateAdjustment`, `QuotLineItmUseRsrcGrant`, `QuotLineItmUsageRsrcPlcy`). Never modify the catalog rate/grant/policy definitions (`RateCard`, `RateCardEntry`, `RateAdjustmentByTier`, `ProductUsageGrant`, `ProductUsageResourcePolicy`) to achieve a negotiated outcome; if a request can only be met by editing the catalog, say so and stop. This read-only rule is about *negotiation* — deliberately bulk-loading the catalog via `importCatalogProducts` (above) is a separate, intended catalog write and is not constrained by it.

## Workflow

Work in stages and verify each one before moving on. Enter at whichever stage the request calls for.

1. **Orient.** Resolve the account, price book, product, and PricebookEntry by SOQL (`references/catalog-and-lookup.md`). For a usage product, confirm its model (`references/usage-models.md`).
2. **Quote.** Create the quote and its lines in one Place call. For usage lines, set `catalogRatesPref: "Fetch"`.
3. **Edit.** PATCH or DELETE lines through Place. Reprice if needed.
4. **Usage (usage lines only).** Read the line's usage detail, then negotiate rates, tiers, grants, commit amounts, or policies — additively on the shadow records (`references/usage-negotiation.md`).
5. **Approve.** Submit when the discount requires it, then review or recall.
6. **Order.** Create orders from the quote, set the shipping address, then activate.
7. **Assets.** Assetization is automatic on activation. Amend, renew, or cancel through the asset APIs.

After every write, verify with a read: `isSuccess`, the committed record, and `CalculationStatus`.

## Reporting back

Report what exists in Salesforce as a result: records created or changed with object, name, and ID; the field values that were set; totals; and anything requested that was not created, in one line. Leave out narration of the steps taken.

## Confirm per org before cutover

- **Activation** requires the shipping-address PATCH first, or it fails.
- **`submit`** uses the org's standard Quote approval process. Confirm that the process and its entry criteria exist (discount of 15% or more). Advanced Approvals `preview` only previews. Submission is the `submit` action.
- **`importCatalogProducts`** is sObject creates plus `pcm/index/deploy`. Confirm the running identity has the Product Import permission.
