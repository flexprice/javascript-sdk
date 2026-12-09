# InvoicingScheduleRequest

## Example Usage

```typescript
import { InvoicingScheduleRequest } from "@flexprice/sdk/sdk/models";

let value: InvoicingScheduleRequest = {
  currency: "Gibraltar Pound",
  periodEnd: "<value>",
  periodStart: "<value>",
};
```

## Fields

| Field                                        | Type                                         | Required                                     | Description                                  |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `contractIds`                                | *string*[]                                   | :heavy_minus_sign:                           | N/A                                          |
| `currency`                                   | *string*                                     | :heavy_check_mark:                           | N/A                                          |
| `periodEnd`                                  | *string*                                     | :heavy_check_mark:                           | YYYY-MM, at most 36 months from period_start |
| `periodStart`                                | *string*                                     | :heavy_check_mark:                           | YYYY-MM                                      |
| `subscriptionIds`                            | *string*[]                                   | :heavy_minus_sign:                           | N/A                                          |