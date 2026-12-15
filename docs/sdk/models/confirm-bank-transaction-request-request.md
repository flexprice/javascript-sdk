# ConfirmBankTransactionRequestRequest

## Example Usage

```typescript
import { ConfirmBankTransactionRequestRequest } from "@flexprice/sdk/sdk/models";

let value: ConfirmBankTransactionRequestRequest = {
  id: "<id>",
  body: {
    lines: [
      {
        invoiceId: "<id>",
      },
    ],
  },
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `id`                                                                                         | *string*                                                                                     | :heavy_check_mark:                                                                           | Bank transaction ID                                                                          |
| `body`                                                                                       | [models.ConfirmBankTransactionRequest](../../sdk/models/confirm-bank-transaction-request.md) | :heavy_check_mark:                                                                           | Customer and invoice amounts                                                                 |