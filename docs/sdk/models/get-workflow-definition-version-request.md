# GetWorkflowDefinitionVersionRequest

## Example Usage

```typescript
import { GetWorkflowDefinitionVersionRequest } from "@flexprice/sdk/sdk/models";

let value: GetWorkflowDefinitionVersionRequest = {
  id: "<id>",
  version: 999969,
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `id`               | *string*           | :heavy_check_mark: | Workflow ID        |
| `version`          | *number*           | :heavy_check_mark: | Version number     |