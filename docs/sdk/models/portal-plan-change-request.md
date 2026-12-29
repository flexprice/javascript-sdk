# PortalPlanChangeRequest

## Example Usage

```typescript
import { PortalPlanChangeRequest } from "@flexprice/sdk/sdk/models";

let value: PortalPlanChangeRequest = {
  targetPlanId: "<id>",
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `checkout`                                                                | [models.PortalCheckoutParams](../../sdk/models/portal-checkout-params.md) | :heavy_minus_sign:                                                        | N/A                                                                       |
| `idempotencyKey`                                                          | *string*                                                                  | :heavy_minus_sign:                                                        | N/A                                                                       |
| `targetPlanId`                                                            | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |