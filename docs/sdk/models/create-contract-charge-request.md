# CreateContractChargeRequest

## Example Usage

```typescript
import { CreateContractChargeRequest } from "@flexprice/sdk/sdk/models";

let value: CreateContractChargeRequest = {
  billingTerms: [],
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `billingPeriod`                                                     | [models.BillingPeriod](../../sdk/models/billing-period.md)          | :heavy_minus_sign:                                                  | N/A                                                                 |
| `billingPeriodCount`                                                | *number*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 |
| `billingTerms`                                                      | [models.BillingTermInput](../../sdk/models/billing-term-input.md)[] | :heavy_check_mark:                                                  | N/A                                                                 |
| `description`                                                       | *string*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 |
| `displayName`                                                       | *string*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 |
| `metadata`                                                          | Record<string, *string*>                                            | :heavy_minus_sign:                                                  | N/A                                                                 |
| `productId`                                                         | *string*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 |
| `productLookupKey`                                                  | *string*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 |
| `totalAmount`                                                       | *string*                                                            | :heavy_minus_sign:                                                  | N/A                                                                 |