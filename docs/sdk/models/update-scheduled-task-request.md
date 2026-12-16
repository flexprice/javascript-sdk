# UpdateScheduledTaskRequest

## Example Usage

```typescript
import { UpdateScheduledTaskRequest } from "@flexprice/sdk/sdk/models";

let value: UpdateScheduledTaskRequest = {};
```

## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `destinations`                                                       | [models.ExportDestination](../../sdk/models/export-destination.md)[] | :heavy_minus_sign:                                                   | Nil keeps; empty uses Flexprice storage.                             |
| `emailConfig`                                                        | [models.ExportEmailConfig](../../sdk/models/export-email-config.md)  | :heavy_minus_sign:                                                   | N/A                                                                  |
| `enabled`                                                            | *boolean*                                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `name`                                                               | *string*                                                             | :heavy_minus_sign:                                                   | N/A                                                                  |
| `schedule`                                                           | [models.ExportSchedule](../../sdk/models/export-schedule.md)         | :heavy_minus_sign:                                                   | N/A                                                                  |