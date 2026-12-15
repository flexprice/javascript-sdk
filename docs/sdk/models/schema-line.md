# SchemaLine

## Example Usage

```typescript
import { SchemaLine } from "@flexprice/sdk/sdk/models";

let value: SchemaLine = {
  invoiceId: "<id>",
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `amount`                                                                                             | *string*                                                                                             | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `invoiceId`                                                                                          | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `invoiceNumber`                                                                                      | *string*                                                                                             | :heavy_minus_sign:                                                                                   | InvoiceNumber is the invoice's number, set when the line is confirmed; a request's value is ignored. |