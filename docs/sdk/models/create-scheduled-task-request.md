# CreateScheduledTaskRequest

## Example Usage

```typescript
import { CreateScheduledTaskRequest } from "@flexprice/sdk/sdk/models";

let value: CreateScheduledTaskRequest = {
  entityType: "usage_analytics",
  interval: "daily",
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `connectionId`                                                                   | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `destinations`                                                                   | [models.ExportDestination](../../sdk/models/export-destination.md)[]             | :heavy_minus_sign:                                                               | Storage targets; excludes connection_id.                                         |
| `emailConfig`                                                                    | [models.ExportEmailConfig](../../sdk/models/export-email-config.md)              | :heavy_minus_sign:                                                               | N/A                                                                              |
| `enabled`                                                                        | *boolean*                                                                        | :heavy_minus_sign:                                                               | N/A                                                                              |
| `entityType`                                                                     | [models.ScheduledTaskEntityType](../../sdk/models/scheduled-task-entity-type.md) | :heavy_check_mark:                                                               | N/A                                                                              |
| `interval`                                                                       | [models.ScheduledTaskInterval](../../sdk/models/scheduled-task-interval.md)      | :heavy_check_mark:                                                               | N/A                                                                              |
| `jobConfig`                                                                      | [models.S3JobConfig](../../sdk/models/s3-job-config.md)                          | :heavy_minus_sign:                                                               | N/A                                                                              |
| `name`                                                                           | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `origin`                                                                         | [models.ExportOrigin](../../sdk/models/export-origin.md)                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `runNow`                                                                         | *boolean*                                                                        | :heavy_minus_sign:                                                               | Manual exports only; starts a run right after creation.                          |
| `runWindow`                                                                      | [models.ExportRunWindow](../../sdk/models/export-run-window.md)                  | :heavy_minus_sign:                                                               | N/A                                                                              |
| `schedule`                                                                       | [models.ExportSchedule](../../sdk/models/export-schedule.md)                     | :heavy_minus_sign:                                                               | N/A                                                                              |
| `sourceConfig`                                                                   | [models.ExportSourceConfig](../../sdk/models/export-source-config.md)            | :heavy_minus_sign:                                                               | N/A                                                                              |