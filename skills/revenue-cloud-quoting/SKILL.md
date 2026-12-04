---
name: revenue-cloud-quoting
description: Create, edit, reprice, approve, and convert Salesforce Revenue Cloud quotes and orders using Headless 360 (the Place Sales Transaction family) and direct Salesforce REST calls, with no revenue-cloud MCP. Covers quote and line create/update/delete, repricing, ramped quotes with groups and segments, quote-to-order, order activation, assetization, approval submit/review/recall, asset amend/renew/cancel, catalog product import, and SOQL/search lookups. Use this skill whenever the user mentions Revenue Cloud, RCA, a quote or quote lines, sales transaction, place or reprice, ramp deals, createOrdersFromQuote, activating an order, amending, renewing or cancelling assets, or quote approvals, even if they never name the API. For negotiating QuantumBit usage rates, grants, or commitments, use quantumbit-quote-usage instead.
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

Read the matching reference file before building a request. The payload shapes are exact.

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

## Workflow

Work in stages and verify each one before moving on. Enter at whichever stage the request calls for.

1. **Orient.** Resolve the account, price book, product, and PricebookEntry by SOQL (`references/catalog-and-lookup.md`).
2. **Quote.** Create the quote and its lines in one Place call.
3. **Edit.** PATCH or DELETE lines through Place. Reprice if needed.
4. **Approve.** Submit when the discount requires it, then review or recall.
5. **Order.** Create orders from the quote, set the shipping address, then activate.
6. **Assets.** Assetization is automatic on activation. Amend, renew, or cancel through the asset APIs.

After every write, verify with a read: `isSuccess`, the committed record, and `CalculationStatus`.

## Reporting back

Report what exists in Salesforce as a result: records created or changed with object, name, and ID; the field values that were set; totals; and anything requested that was not created, in one line. Leave out narration of the steps taken.

## Confirm per org before cutover

- **Activation** requires the shipping-address PATCH first, or it fails.
- **`submit`** uses the org's standard Quote approval process. Confirm that the process and its entry criteria exist (discount of 15% or more). Advanced Approvals `preview` only previews. Submission is the `submit` action.
- **`importCatalogProducts`** is sObject creates plus `pcm/index/deploy`. Confirm the running identity has the Product Import permission.
