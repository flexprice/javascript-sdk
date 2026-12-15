# BanktransactionSummary

## Example Usage

```typescript
import { BanktransactionSummary } from "@flexprice/sdk/sdk/models";

let value: BanktransactionSummary = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `autoMatch`                                                                                       | Record<string, [models.BanktransactionAutoMatch](../../sdk/models/banktransaction-auto-match.md)> | :heavy_minus_sign:                                                                                | AutoMatch says, per currency, how the customer payments among the bank lines were matched.        |
| `availableCurrencies`                                                                             | *string*[]                                                                                        | :heavy_minus_sign:                                                                                | AvailableCurrencies are the currencies under every filter but currency, sorted.                   |
| `counts`                                                                                          | Record<string, *number*>                                                                          | :heavy_minus_sign:                                                                                | N/A                                                                                               |
| `matchedInRange`                                                                                  | Record<string, *string*>                                                                          | :heavy_minus_sign:                                                                                | MatchedInRange is what confirmed lines applied to invoices; their unapplied amounts are left out. |
| `needsReviewAmount`                                                                               | Record<string, *string*>                                                                          | :heavy_minus_sign:                                                                                | N/A                                                                                               |
| `unmatchedCash`                                                                                   | Record<string, *string*>                                                                          | :heavy_minus_sign:                                                                                | N/A                                                                                               |