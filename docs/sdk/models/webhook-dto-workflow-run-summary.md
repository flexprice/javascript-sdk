# WebhookDtoWorkflowRunSummary

## Example Usage

```typescript
import { WebhookDtoWorkflowRunSummary } from "@flexprice/sdk/sdk/models";

let value: WebhookDtoWorkflowRunSummary = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `completedAt`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `error`                                                                                       | [models.WorkflowRunError](../../sdk/models/workflow-run-error.md)                             | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `idempotencyKey`                                                                              | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `startedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [models.WorkflowRunStatus](../../sdk/models/workflow-run-status.md)                           | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `workflowDefinitionId`                                                                        | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `workflowDefinitionVersionId`                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |