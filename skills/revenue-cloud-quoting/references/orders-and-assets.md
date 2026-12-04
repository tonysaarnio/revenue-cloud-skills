# Orders and Assets

All paths are under `/services/data/v68.0`. Standard-action responses are an array of `{ "isSuccess", "outputValues", "errors" }`.

## Create orders from a quote

Creates a Draft order. Run it only when the user asks.

```
POST /services/data/v68.0/actions/standard/createOrdersFromQuote
```

```json
{ "inputs": [ { "quoteId": "0Q0000000000001AAA", "orderCreationMethod": "CreateSingleOrder" } ] }
```

Split a quote into multiple orders by group:

```json
{ "inputs": [ { "quoteId": "0Q0000000000001AAA", "orderCreationMethod": "CreateOrderByGroup" } ] }
```

or by a line field:

```json
{ "inputs": [ { "quoteId": "0Q0000000000001AAA", "orderCreationMethod": "CreateOrderByField", "orderCreationParameters": { "splitFieldName": "Product2Id" } } ] }
```

or create a partial order from selected lines:

```json
{ "inputs": [ { "quoteId": "0Q0000000000001AAA", "quoteLineItemIds": ["0QL000000000001AAA","0QL000000000002AAA"] } ] }
```

Response (trimmed):

```json
[ { "isSuccess": true, "outputValues": { "orderIds": ["801000000000001AAA"] } } ]
```

If the quote is ramped, every ramped `QuoteLineItem` must have a non-null `SegmentType` first. See `ramped-quotes.md`.

## Activate an order

Set the Order's shipping address **first**. The order inherits none from the account, and activation fails without it. Then activate. Activated orders cannot be deleted, and activation auto-generates the BillingSchedule and Asset, so get the user's explicit go-ahead before this step.

Step 1: shipping address. The values below are an example — use the order's real shipping address, not these literals.

```
PATCH /services/data/v68.0/sobjects/Order/801000000000001AAA
```

```json
{ "ShippingStreet": "[ShippingStreet]", "ShippingCity": "[ShippingCity]", "ShippingState": "[ShippingState]", "ShippingPostalCode": "[ShippingPostalCode]", "ShippingCountry": "[ShippingCountry]" }
```

Step 2: activate.

```
PATCH /services/data/v68.0/sobjects/Order/801000000000001AAA
```

```json
{ "Status": "Activated" }
```

Alternative (one invocable action instead of the status PATCH):

```
POST /services/data/v68.0/actions/standard/activateOrderAction
```

```json
{ "inputs": [ { "cartId": "801000000000001AAA", "orderStatus": "Activated", "runAsync": false } ] }
```

## Order to asset

Assetization is automatic on activation for Revenue Cloud orders. Use this only for explicit or repeat assetization.

```
POST /services/data/v68.0/actions/standard/createOrUpdateAssetFromOrder
```

```json
{ "inputs": [ { "orderId": "801000000000001AAA" } ] }
```

## Amend assets

For usage products set `outputRecordType: "Quote"`, then create an order from the amendment quote.

```
POST /services/data/v68.0/connect/revenue-management/assets/actions/amend
```

```json
{ "assetIds": ["02i000000000001AAA"], "amendmentStartDate": "2026-11-15T00:00:00.000Z", "quantityChange": 5, "outputRecordType": "Quote" }
```

Invocable-action alternative:

```
POST /services/data/v68.0/actions/standard/initiateAmendment
```

```json
{ "inputs": [ { "amendAssetIds": "02i000000000001AAA", "amendStartDate": "2026-11-15T00:00:00.000Z", "quantityChange": 5, "amendOutputType": "Quote" } ] }
```

## Renew assets

```
POST /services/data/v68.0/connect/revenue-management/assets/actions/renew
```

```json
{ "assetIds": ["02i000000000001AAA"], "outputRecordType": "Quote", "renewalStartDate": "2027-01-01T00:00:00.000Z" }
```

`renewalStartDate` is required for early renewals and for renewing expired assets. Invocable alternative: `/actions/standard/initiateRenewal`.

## Cancel assets

All assets in one request must belong to the same price book.

```
POST /services/data/v68.0/connect/revenue-management/assets/actions/cancel
```

```json
{ "assetIds": ["02i000000000001AAA"], "cancellationDate": "2026-12-31T00:00:00.000Z", "outputRecordType": "Quote" }
```

Invocable alternative: `/actions/standard/initiateCancellation`.
