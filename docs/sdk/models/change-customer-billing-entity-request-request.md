# ChangeCustomerBillingEntityRequestRequest

## Example Usage

```typescript
import { ChangeCustomerBillingEntityRequestRequest } from "@flexprice/sdk/sdk/models";

let value: ChangeCustomerBillingEntityRequestRequest = {
  id: "<id>",
  body: {
    billingEntityId: "<id>",
  },
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                    | *string*                                                                                                | :heavy_check_mark:                                                                                      | Customer ID                                                                                             |
| `body`                                                                                                  | [models.ChangeCustomerBillingEntityRequest](../../sdk/models/change-customer-billing-entity-request.md) | :heavy_check_mark:                                                                                      | Target billing entity                                                                                   |