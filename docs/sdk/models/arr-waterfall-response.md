# ArrWaterfallResponse

## Example Usage

```typescript
import { ArrWaterfallResponse } from "@flexprice/sdk/sdk/models";

let value: ArrWaterfallResponse = {};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `asOf`                                                                             | *string*                                                                           | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `currencies`                                                                       | *string*[]                                                                         | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `currency`                                                                         | *string*                                                                           | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `items`                                                                            | [models.ArrWaterfallItem](../../sdk/models/arr-waterfall-item.md)[]                | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `pagination`                                                                       | [models.PaginationResponse](../../sdk/models/pagination-response.md)               | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `status`                                                                           | [models.ARRWaterfallStatus](../../sdk/models/arr-waterfall-status.md)              | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `totals`                                                                           | [models.ArrWaterfallPeriodTotal](../../sdk/models/arr-waterfall-period-total.md)[] | :heavy_minus_sign:                                                                 | N/A                                                                                |