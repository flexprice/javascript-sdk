# IgnoreBankTransactionRequest

## Example Usage

```typescript
import { IgnoreBankTransactionRequest } from "@flexprice/sdk/sdk/models";

let value: IgnoreBankTransactionRequest = {
  id: "<id>",
  body: {},
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `id`                                                                                       | *string*                                                                                   | :heavy_check_mark:                                                                         | Bank transaction ID                                                                        |
| `body`                                                                                     | [models.BankTransactionReasonRequest](../../sdk/models/bank-transaction-reason-request.md) | :heavy_check_mark:                                                                         | Why                                                                                        |