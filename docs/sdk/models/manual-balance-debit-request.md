# ManualBalanceDebitRequest

## Example Usage

```typescript
import { ManualBalanceDebitRequest } from "@flexprice/sdk/sdk/models";

let value: ManualBalanceDebitRequest = {
  credits: "<value>",
  idempotencyKey: "<value>",
  transactionReason: "PURCHASED_CREDIT_INVOICED",
};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `credits`                                                          | *string*                                                           | :heavy_check_mark:                                                 | credits is the number of credits to debit from the wallet          |
| `description`                                                      | *string*                                                           | :heavy_minus_sign:                                                 | description to add any specific details about the transaction      |
| `idempotencyKey`                                                   | *string*                                                           | :heavy_check_mark:                                                 | idempotency_key is a unique key for the transaction                |
| `metadata`                                                         | Record<string, *string*>                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `transactionReason`                                                | [models.TransactionReason](../../sdk/models/transaction-reason.md) | :heavy_check_mark:                                                 | N/A                                                                |