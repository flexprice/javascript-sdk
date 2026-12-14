# DebitWalletRequest

## Example Usage

```typescript
import { DebitWalletRequest } from "@flexprice/sdk/sdk/models";

let value: DebitWalletRequest = {
  id: "<id>",
  body: {
    credits: "<value>",
    idempotencyKey: "<value>",
    transactionReason: "FREE_CREDIT_GRANT",
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `id`                                                                                 | *string*                                                                             | :heavy_check_mark:                                                                   | Wallet ID                                                                            |
| `body`                                                                               | [models.ManualBalanceDebitRequest](../../sdk/models/manual-balance-debit-request.md) | :heavy_check_mark:                                                                   | Debit request                                                                        |