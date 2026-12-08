# ReportParams

## Example Usage

```typescript
import { ReportParams } from "@flexprice/sdk/sdk/models";

let value: ReportParams = {
  shape: "scalar",
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `currency`                                                            | *string*                                                              | :heavy_minus_sign:                                                    | N/A                                                                   |
| `dimensions`                                                          | *string*[]                                                            | :heavy_minus_sign:                                                    | N/A                                                                   |
| `filters`                                                             | [models.ReportParamFilter](../../sdk/models/report-param-filter.md)[] | :heavy_minus_sign:                                                    | N/A                                                                   |
| `grain`                                                               | [models.ReportParamsGrain](../../sdk/models/report-params-grain.md)   | :heavy_minus_sign:                                                    | N/A                                                                   |
| `shape`                                                               | [models.ReportParamsShape](../../sdk/models/report-params-shape.md)   | :heavy_check_mark:                                                    | N/A                                                                   |