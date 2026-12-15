# ReopenBankTransactionRequest

## Example Usage

```typescript
import { ReopenBankTransactionRequest } from "@flexprice/sdk/sdk/models";

let value: ReopenBankTransactionRequest = {
  id: "<id>",
  body: {},
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `id`                                                                                       | *string*                                                                                   | :heavy_check_mark:                                                                         | Bank transaction ID                                                                        |
| `body`                                                                                     | [models.BankTransactionReasonRequest](../../sdk/models/bank-transaction-reason-request.md) | :heavy_check_mark:                                                                         | Why                                                                                        |