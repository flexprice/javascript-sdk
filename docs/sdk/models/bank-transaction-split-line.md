# BankTransactionSplitLine

## Example Usage

```typescript
import { BankTransactionSplitLine } from "@flexprice/sdk/sdk/models";

let value: BankTransactionSplitLine = {
  invoiceId: "<id>",
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `amount`                                                                                             | *string*                                                                                             | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `invoiceId`                                                                                          | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `invoiceNumber`                                                                                      | *string*                                                                                             | :heavy_minus_sign:                                                                                   | InvoiceNumber is the invoice's number, set when the line is confirmed; a request's value is ignored. |