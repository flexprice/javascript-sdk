# ContractScheduleMonth

## Example Usage

```typescript
import { ContractScheduleMonth } from "@flexprice/sdk/sdk/models";

let value: ContractScheduleMonth = {};
```

## Fields

| Field                                   | Type                                    | Required                                | Description                             |
| --------------------------------------- | --------------------------------------- | --------------------------------------- | --------------------------------------- |
| `arr`                                   | *string*                                | :heavy_minus_sign:                      | N/A                                     |
| `invoiced`                              | *string*                                | :heavy_minus_sign:                      | N/A                                     |
| `invoicedBySource`                      | Record<string, *string*>                | :heavy_minus_sign:                      | Keyed like ContractScheduleLine.Source. |
| `period`                                | *string*                                | :heavy_minus_sign:                      | YYYY-MM                                 |
| `recognized`                            | *string*                                | :heavy_minus_sign:                      | N/A                                     |
| `recognizedBySource`                    | Record<string, *string*>                | :heavy_minus_sign:                      | N/A                                     |