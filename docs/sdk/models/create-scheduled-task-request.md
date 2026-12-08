# CreateScheduledTaskRequest

## Example Usage

```typescript
import { CreateScheduledTaskRequest } from "@flexprice/sdk/sdk/models";

let value: CreateScheduledTaskRequest = {
  entityType: "credit_usage",
  interval: "daily",
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `connectionId`                                                                   | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `enabled`                                                                        | *boolean*                                                                        | :heavy_minus_sign:                                                               | N/A                                                                              |
| `entityType`                                                                     | [models.ScheduledTaskEntityType](../../sdk/models/scheduled-task-entity-type.md) | :heavy_check_mark:                                                               | N/A                                                                              |
| `interval`                                                                       | [models.ScheduledTaskInterval](../../sdk/models/scheduled-task-interval.md)      | :heavy_check_mark:                                                               | N/A                                                                              |
| `jobConfig`                                                                      | [models.S3JobConfig](../../sdk/models/s3-job-config.md)                          | :heavy_minus_sign:                                                               | N/A                                                                              |
| `name`                                                                           | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `schedule`                                                                       | [models.ExportSchedule](../../sdk/models/export-schedule.md)                     | :heavy_minus_sign:                                                               | N/A                                                                              |
| `sourceConfig`                                                                   | [models.ExportSourceConfig](../../sdk/models/export-source-config.md)            | :heavy_minus_sign:                                                               | N/A                                                                              |