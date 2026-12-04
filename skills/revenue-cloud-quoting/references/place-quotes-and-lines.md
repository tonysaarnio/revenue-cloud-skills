# Place: Quotes and Lines

All four operations below use the same endpoint. The operation is set by `attributes.method` on each record.

```
POST /services/data/v68.0/connect/rev/sales-transaction/actions/place
```

## Create a quote with lines

Create a quote with one or more lines in a single call. Use `QuoteAccountId`, not `AccountId`. Place is the only path that sets `BillingFrequency` and `BillingTreatmentId`, so it handles term-defined products natively.

```json
{
  "pricingPref": "System",
  "graph": {
    "graphId": "createQuote",
    "records": [
      {
        "referenceId": "refQuote",
        "record": {
          "attributes": { "type": "Quote", "method": "POST" },
          "Name": "Acme Q1 Quote",
          "QuoteAccountId": "001000000000001AAA",
          "Pricebook2Id": "01s000000000001AAA"
        }
      },
      {
        "referenceId": "refLine0",
        "record": {
          "attributes": { "type": "QuoteLineItem", "method": "POST" },
          "QuoteId": "@{refQuote.id}",
          "Product2Id": "01t000000000001AAA",
          "PricebookEntryId": "01u000000000001AAA",
          "Quantity": "10",
          "StartDate": "2026-11-01",
          "SubscriptionTerm": 12,
          "SubscriptionTermUnit": "Months"
        }
      }
    ]
  }
}
```

`@{refQuote.id}` forward-references another record in the same graph. Add more `QuoteLineItem` records to the same graph for more lines.

Response (trimmed):

```json
{ "salesTransactionId": "0Q0000000000001AAA", "isSuccess": true }
```

On `isSuccess: false` the header is still committed. Read the returned id and inspect `errorResponse` before doing anything else.

A create graph needs no `CurrencyIsoCode`, `UnitPrice`, `BillingFrequency`, or opportunity. On a live org, Place Sales Transaction priced the line from the PricebookEntry, set `BillingFrequency` and `PricingTermCount` itself, and inherited USD from the account. The Place Quote API (`/commerce/quotes/actions/place`) needed those extras in the same org.

## Update lines (PATCH graph)

Change quantity, discount, term, dates, period boundary, or unit price. The engine auto-reprices, so no separate reprice call is needed.

```json
{
  "pricingPref": "System",
  "graph": {
    "graphId": "updateLines",
    "records": [
      {
        "referenceId": "0Q0000000000001AAA",
        "record": {
          "attributes": { "type": "Quote", "method": "PATCH", "id": "0Q0000000000001AAA" }
        }
      },
      {
        "referenceId": "0QL000000000001AAA",
        "record": {
          "attributes": { "type": "QuoteLineItem", "method": "PATCH", "id": "0QL000000000001AAA" },
          "Quantity": "25",
          "Discount": 15
        }
      }
    ]
  }
}
```

`Discount` is a whole-number percent: `15` means 15%.

**Every PATCH graph needs three things.** Each was verified on a live org, and each failure is silent about the fix:

- Include the parent Quote as a PATCH record, even when changing nothing on it. A line-only graph fails with "No quote found in the record list".
- Put the record's Id in `attributes.id`. An `Id` field in the body alone fails with "Can't find the id attribute in the header".
- Set each record's `referenceId` to its own Id, the same rule the ramp steps use.

## Delete lines (DELETE graph)

Use the same shape that works for PATCH: the parent Quote as a PATCH record, `attributes.id` on every record, and `referenceId` equal to the record's own Id. This DELETE shape has not been run on a live org yet.

```json
{
  "graph": {
    "graphId": "deleteLines",
    "records": [
      {
        "referenceId": "0Q0000000000001AAA",
        "record": {
          "attributes": { "type": "Quote", "method": "PATCH", "id": "0Q0000000000001AAA" }
        }
      },
      {
        "referenceId": "0QL000000000001AAA",
        "record": {
          "attributes": { "type": "QuoteLineItem", "method": "DELETE", "id": "0QL000000000001AAA" }
        }
      }
    ]
  }
}
```

## Reprice

There is no separate reprice endpoint. Send the quote header with `pricingPref: "Force"` for a full reprice (recalculate every line even when nothing changed), or `"System"` to refresh.

```json
{
  "pricingPref": "Force",
  "graph": {
    "graphId": "reprice",
    "records": [
      {
        "referenceId": "0Q0000000000001AAA",
        "record": {
          "attributes": { "type": "Quote", "method": "PATCH", "id": "0Q0000000000001AAA" }
        }
      }
    ]
  }
}
```

## Verify

Poll the quote until pricing settles:

```
GET /services/data/v68.0/query/?q=SELECT+Id,CalculationStatus+FROM+Quote+WHERE+Id='0Q0000000000001AAA'
```

`CalculationStatus` reads `CompletedWithPricing` when pricing is done on a priced quote (seen on a live org after create, discount, and `Force` reprice). Treat any `Completed*` value as settled and any `Failed*` or in-progress value as not yet done. Read the lines back with SOQL on `QuoteLineItem` to confirm quantity, discount, dates, and totals.

## Changing billing fields later

A Place PATCH on the line changes billing fields. This path is already on Headless and needs no other change.
