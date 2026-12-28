# ContractScheduleLine

## Example Usage

```typescript
import { ContractScheduleLine } from "@flexprice/sdk/sdk/models";

let value: ContractScheduleLine = {};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `amount`                                                     | *string*                                                     | :heavy_minus_sign:                                           | N/A                                                          |
| `periodEnd`                                                  | [Date](../../types/rfcdate.md)                               | :heavy_minus_sign:                                           | PeriodEnd is the last day the line covers.                   |
| `periodStart`                                                | [Date](../../types/rfcdate.md)                               | :heavy_minus_sign:                                           | N/A                                                          |
| `source`                                                     | *string*                                                     | :heavy_minus_sign:                                           | Source is the product's path in the review, e.g. charges[0]. |