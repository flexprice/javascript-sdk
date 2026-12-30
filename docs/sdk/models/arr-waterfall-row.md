# ArrWaterfallRow

## Example Usage

```typescript
import { ArrWaterfallRow } from "@flexprice/sdk/sdk/models";

let value: ArrWaterfallRow = {};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `customerId`                                                                   | *string*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `customerName`                                                                 | *string*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `periods`                                                                      | [models.ArrWaterfallRowPeriod](../../sdk/models/arr-waterfall-row-period.md)[] | :heavy_minus_sign:                                                             | N/A                                                                            |
| `productId`                                                                    | *string*                                                                       | :heavy_minus_sign:                                                             | empty for ARR without a product                                                |
| `productName`                                                                  | *string*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |