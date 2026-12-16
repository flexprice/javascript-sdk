# ReportingUnit

## Example Usage

```typescript
import { ReportingUnit } from "@flexprice/sdk/sdk/models";

let value: ReportingUnit = {};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `conversionRate`                                 | *string*                                         | :heavy_minus_sign:                               | Base units per reporting unit. Must be positive. |
| `unitPlural`                                     | *string*                                         | :heavy_minus_sign:                               | Display unit label, plural (e.g. "seconds")      |
| `unitSingular`                                   | *string*                                         | :heavy_minus_sign:                               | Display unit label, singular (e.g. "second")     |