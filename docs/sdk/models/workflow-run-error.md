# WorkflowRunError

## Example Usage

```typescript
import { WorkflowRunError } from "@flexprice/sdk/sdk/models";

let value: WorkflowRunError = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `message`                                                             | *string*                                                              | :heavy_minus_sign:                                                    | N/A                                                                   |
| `stepId`                                                              | *string*                                                              | :heavy_minus_sign:                                                    | StepID is the failed step; empty when the run stopped outside a step. |