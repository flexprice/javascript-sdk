# CompleteDraftRequest

## Example Usage

```typescript
import { CompleteDraftRequest } from "@flexprice/sdk/sdk/models";

let value: CompleteDraftRequest = {
  charges: [
    {
      billingTerms: [
        {
          kind: "recurring",
          valueType: "fixed",
        },
      ],
    },
  ],
  currency: "Dobra",
  termEnd: new Date("2026-12-21T23:16:39.183Z"),
  termStart: new Date("2024-04-21T14:21:18.769Z"),
  timezone: "Indian/Reunion",
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `activate`                                                                                                      | *boolean*                                                                                                       | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |
| `charges`                                                                                                       | [models.CreateContractChargeRequest](../../sdk/models/create-contract-charge-request.md)[]                      | :heavy_check_mark:                                                                                              | Charges set the subscription's frequency: the shortest charge billing period, monthly when there is none.       |
| `contractValue`                                                                                                 | *string*                                                                                                        | :heavy_minus_sign:                                                                                              | ContractValue is the agreed total; the performance obligations' allocations must add up to it. Omitted means 0. |
| `currency`                                                                                                      | *string*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `customer`                                                                                                      | [models.CreateCustomerRequest](../../sdk/models/create-customer-request.md)                                     | :heavy_minus_sign:                                                                                              | Request object for creating a new customer in the system                                                        |
| `customerId`                                                                                                    | *string*                                                                                                        | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |
| `paymentTermsDays`                                                                                              | *number*                                                                                                        | :heavy_minus_sign:                                                                                              | PaymentTermsDays is the days after the issue date an invoice falls due; only with DAYS.                         |
| `paymentTermsType`                                                                                              | [models.PaymentTermsType](../../sdk/models/payment-terms-type.md)                                               | :heavy_minus_sign:                                                                                              | DAYS (due payment_terms_days after the issue date), DUE_ON_RECEIPT, END_OF_MONTH or END_OF_NEXT_MONTH.          |
| `performanceObligations`                                                                                        | [models.CreatePOBRequest](../../sdk/models/create-pob-request.md)[]                                             | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |
| `planId`                                                                                                        | *string*                                                                                                        | :heavy_minus_sign:                                                                                              | PlanID defaults to a shared plan with no prices.                                                                |
| `products`                                                                                                      | [models.CreateProductRequest](../../sdk/models/create-product-request.md)[]                                     | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |
| `termEnd`                                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                   | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `termStart`                                                                                                     | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                   | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `timezone`                                                                                                      | *string*                                                                                                        | :heavy_check_mark:                                                                                              | Timezone is the IANA timezone the contract, its customer and subscription bill in.                              |