# ChangeCustomerBillingEntityRequest

## Example Usage

```typescript
import { ChangeCustomerBillingEntityRequest } from "@flexprice/sdk/sdk/models";

let value: ChangeCustomerBillingEntityRequest = {
  billingEntityId: "<id>",
};
```

## Fields

| Field                                                                                                                                   | Type                                                                                                                                    | Required                                                                                                                                | Description                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `billingEntityId`                                                                                                                       | *string*                                                                                                                                | :heavy_check_mark:                                                                                                                      | billing_entity_id is the billing entity that bills the customer from now on                                                             |
| `reassignTaxRates`                                                                                                                      | *boolean*                                                                                                                               | :heavy_minus_sign:                                                                                                                      | reassign_tax_rates replaces the customer's tax rates with the new entity's auto-apply default rates; existing rates are kept when false |