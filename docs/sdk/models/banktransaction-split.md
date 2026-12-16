# BanktransactionSplit

## Example Usage

```typescript
import { BanktransactionSplit } from "@flexprice/sdk/sdk/models";

let value: BanktransactionSplit = {};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `customerName`                                                             | *string*                                                                   | :heavy_minus_sign:                                                         | CustomerName is the confirmed customer's name when the line was confirmed. |
| `lines`                                                                    | [models.SchemaLine](../../sdk/models/schema-line.md)[]                     | :heavy_minus_sign:                                                         | N/A                                                                        |
| `unappliedAmount`                                                          | *string*                                                                   | :heavy_minus_sign:                                                         | N/A                                                                        |