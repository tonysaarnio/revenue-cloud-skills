# Ramped Quotes (Groups and Segments)

Ramps run on `POST /connect/rev/sales-transaction/actions/place` (with `groupRampAction`) and `POST /connect/rev/sales-transaction/actions/clone`. Both are under `/services/data/v68.0`.

## Rules

- Usage-based products cannot be ramped. Confirm the product is not usage-based first.
- Use `SegmentType: "Yearly"` (not `"Ramp"`). Valid values: `Yearly`, `Custom`, `FreeTrial`, `Prorated`.
- For `EditGroup` and `EditRampSchedule`, set each record's `referenceId` to its own Id and set `attributes.id` as well. Otherwise the call fails with "Index 0 out of bounds" or "No quote found in the record list".
- Do not set `RampIdentifier` or `SegmentIdentifier` yourself. `EditGroup` generates them.
- Give every segment explicit `StartDate` and `EndDate` values. Do not rely on `SubscriptionTerm` for segment length.
- Adding segments is a `clone` call, not a `groupRampAction`.
- Create the group first, then the line. Wrapping existing lines in a new group fails ("You can't convert a ramp schedule group into a ramp segment").

## Steps

1. **Create the quote.** One Place call (`pricingPref: "System"`) with: the Quote; a parent `QuoteLineGroup` with `Type: "RampScheduleGroup"`; a child `QuoteLineGroup` "Year 1" with `ParentQuoteLineGroupId` set to the parent; and the Year 1 `QuoteLineItem` in the child group (Quantity, UnitPrice, StartDate, EndDate for that year).
2. **Convert Year 1 to segment 1.** Place with `groupRampAction: "EditGroup"`. Include the Quote as a PATCH record and the Year 1 group as a PATCH record with `IsRamped: true`, `SegmentType: "Yearly"`, `StartDate`, `EndDate`. This sets `SegmentType` on the group only. The line's `SegmentType` stays blank until step 7.
3. **Validate.** Query the Year 1 line and confirm `RampIdentifier` and `SegmentIdentifier` are populated and the group shows `IsRamped = true`. Do not clone until they are. Expect the line's `SegmentType` to be blank at this point. It is set in step 7 and must be non-null on every ramped line before you convert the quote to an order.
4. **Add segments.** Call clone, once per extra year, each time cloning the newest segment:

   ```
   POST /services/data/v68.0/connect/rev/sales-transaction/actions/clone
   ```

   ```json
   { "salesTransactionId": "<QuoteId>", "recordIds": ["<lastRampedGroupId>"], "options": { "lineScope": "AllLines" } }
   ```

5. **Wait for each clone.** The call returns success before the new group exists. Re-query `QuoteLineGroup` until it appears, then confirm its dates are consecutive, its line shares the same `RampIdentifier`, and it has its own `SegmentIdentifier`.
6. **Rename and align dates.** Place with `groupRampAction: "EditRampSchedule"`, patching every segment group with its final `Name` ("Year 1", "Year 2", ...) and `StartDate` / `EndDate`. Cloned segments come back named like "Year 1 - Year 2".
7. **Set ramp values.** Place with `pricingPref: "Force"`: set `RampUpliftType` (`Standard` or `Compound`) on the schedule group, and `Quantity` and `UnitPriceUplift` on each later segment's line. **Also set `SegmentType` (`Yearly`, matching the groups) on every ramped quote line, including Year 1's.** `EditGroup` and clone set it on the groups only and leave the lines blank. Blank line values carry onto the order and activation then fails (see Troubleshooting). Verified 2026-10-28: a separate Place PATCH (`pricingPref: "Force"`, `taxPref: "Skip"`) setting `SegmentType: "Yearly"` on all lines worked. Sending it inside this call is untested.
8. **Read back.** Check `Quote.CalculationStatus`, then each segment's name, dates, quantity, and uplift.

## Other ramp actions

- `AddProducts`: add a product to the current and subsequent segments.
- `DeleteProducts`: remove a product from the current and subsequent segments.
- `DeleteSegment`: delete the first or last segment only, to avoid date gaps.
- `ConvertToNonRampedGroup`: strip the ramp fields from a group.

## Troubleshooting

- "Select a product that isn't usage-based to ramp that product": the product is usage-based and cannot be ramped.
- "You can't convert a ramp schedule group into a ramp segment": create the group before the line instead of wrapping existing lines.
- "Index 0 out of bounds" or "No quote found in the record list": check `referenceId` and `attributes.id` on every record.
- Clone succeeded but no new segment: wait and re-query.
- Activation fails with "The required ItemSegmentType field is missing" (names an order product group): the quote lines had a blank `SegmentType`, and conversion copied the blank onto the order products. Fix: PATCH `SegmentType` (`Yearly`) on every ramped quote line, wait for the quote to reprice, delete the Draft order, run `createOrdersFromQuote` again, confirm the new order products show `SegmentType`, then activate. Verified 2026-10-28 on a 3-segment Yearly ramp: activation then succeeded and created one asset with one period per segment.
- Before converting a ramped quote to an order, check that every ramped `QuoteLineItem` has a non-null `SegmentType`.
