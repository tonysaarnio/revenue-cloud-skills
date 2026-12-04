# Catalog Import and Lookups

All paths are under `/services/data/v68.0`.

## SOQL (deterministic reads)

Use for all keyed read-backs: PricebookEntry, BillingTreatment, QuoteLineGroup, QuoteLineItem, and `CalculationStatus` polling.

```
GET /services/data/v68.0/query/?q=SELECT+Id,CalculationStatus+FROM+Quote+WHERE+Id='0Q0000000000001AAA'
```

Response:

```json
{ "totalSize": 1, "done": true, "records": [ { "Id": "0Q0000000000001AAA", "CalculationStatus": "CompletedWithPricing" } ] }
```

## Search (fuzzy matching)

Prefer SOQL for exact lookups. Use search only for fuzzy name matching.

Generic record search:

```
GET /services/data/v68.0/parameterizedSearch/?q=Acme&sobject=Account&Account.fields=Id,Name
```

Product fuzzy search, filter, and sort through PCM:

```
POST /services/data/v68.0/connect/pcm/products
```

```json
{ "searchTerm": "widget", "pageSize": 20 }
```

## Import catalog products

There is no single "import" verb. Create the catalog records (Product2, ProductSellingModel, PricebookEntry, ProductCategoryProduct, and so on) with sObject Collections, then rebuild the search index so the products are findable. Confirm the running identity has the Product Import permission first.

Step 1: create records (up to 200 per call).

```
POST /services/data/v68.0/composite/sobjects
```

```json
{
  "allOrNone": true,
  "records": [
    { "attributes": { "type": "Product2" }, "Name": "Widget Pro", "ProductCode": "WIDGET-PRO", "IsActive": true },
    { "attributes": { "type": "Product2" }, "Name": "Widget Lite", "ProductCode": "WIDGET-LITE", "IsActive": true }
  ]
}
```

Step 2: rebuild the PCM search index (async; allow a few minutes).

```
POST /services/data/v68.0/connect/pcm/index/deploy
```

```json
{ "snapshot": { "activationType": "IMMEDIATE" }, "buildType": "FULL" }
```
