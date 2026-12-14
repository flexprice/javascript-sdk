# ExportSchedule

## Example Usage

```typescript
import { ExportSchedule } from "@flexprice/sdk/sdk/models";

let value: ExportSchedule = {
  timezone: "America/Paramaribo",
};
```

## Fields

| Field                             | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `dayOfMonth`                      | *number*                          | :heavy_minus_sign:                | Required for monthly.             |
| `dayOfWeek`                       | *number*                          | :heavy_minus_sign:                | Required for weekly; 0 is Sunday. |
| `hour`                            | *number*                          | :heavy_minus_sign:                | N/A                               |
| `minute`                          | *number*                          | :heavy_minus_sign:                | N/A                               |
| `timezone`                        | *string*                          | :heavy_check_mark:                | N/A                               |