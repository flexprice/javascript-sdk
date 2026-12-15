# ConfirmBankTransactionRequest

## Example Usage

```typescript
import { ConfirmBankTransactionRequest } from "@flexprice/sdk/sdk/models";

let value: ConfirmBankTransactionRequest = {
  lines: [],
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `customerId`                                                                         | *string*                                                                             | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `lines`                                                                              | [models.BankTransactionSplitLine](../../sdk/models/bank-transaction-split-line.md)[] | :heavy_check_mark:                                                                   | N/A                                                                                  |