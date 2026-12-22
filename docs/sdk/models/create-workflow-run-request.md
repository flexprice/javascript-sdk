# CreateWorkflowRunRequest

## Example Usage

```typescript
import { CreateWorkflowRunRequest } from "@flexprice/sdk/sdk/models";

let value: CreateWorkflowRunRequest = {
  idempotencyKey: "<value>",
};
```

## Fields

| Field                         | Type                          | Required                      | Description                   |
| ----------------------------- | ----------------------------- | ----------------------------- | ----------------------------- |
| `idempotencyKey`              | *string*                      | :heavy_check_mark:            | N/A                           |
| `input`                       | Record<string, *any*>         | :heavy_minus_sign:            | N/A                           |
| `workflowDefinitionId`        | *string*                      | :heavy_minus_sign:            | N/A                           |
| `workflowDefinitionLookupKey` | *string*                      | :heavy_minus_sign:            | N/A                           |