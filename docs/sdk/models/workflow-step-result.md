# WorkflowStepResult

## Example Usage

```typescript
import { WorkflowStepResult } from "@flexprice/sdk/sdk/models";

let value: WorkflowStepResult = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `error`                                                               | [models.WorkflowRunError](../../sdk/models/workflow-run-error.md)     | :heavy_minus_sign:                                                    | N/A                                                                   |
| `output`                                                              | Record<string, *any*>                                                 | :heavy_minus_sign:                                                    | N/A                                                                   |
| `status`                                                              | [models.WorkflowStepStatus](../../sdk/models/workflow-step-status.md) | :heavy_minus_sign:                                                    | N/A                                                                   |