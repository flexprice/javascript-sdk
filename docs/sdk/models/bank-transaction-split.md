# BankTransactionSplit

## Example Usage

```typescript
import { BankTransactionSplit } from "@flexprice/sdk/sdk/models";

let value: BankTransactionSplit = {};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `customerName`                                                                       | *string*                                                                             | :heavy_minus_sign:                                                                   | CustomerName is the confirmed customer's name when the line was confirmed.           |
| `lines`                                                                              | [models.BankTransactionSplitLine](../../sdk/models/bank-transaction-split-line.md)[] | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `unappliedAmount`                                                                    | *string*                                                                             | :heavy_minus_sign:                                                                   | N/A                                                                                  |