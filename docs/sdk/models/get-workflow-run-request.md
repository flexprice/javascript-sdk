# GetWorkflowRunRequest

## Example Usage

```typescript
import { GetWorkflowRunRequest } from "@flexprice/sdk/sdk/models";

let value: GetWorkflowRunRequest = {
  id: "<id>",
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `id`                                                  | *string*                                              | :heavy_check_mark:                                    | Workflow run ID                                       |
| `expand`                                              | *string*                                              | :heavy_minus_sign:                                    | Comma-separated fields to expand: workflow_definition |