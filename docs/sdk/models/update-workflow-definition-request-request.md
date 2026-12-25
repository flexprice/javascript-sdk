# UpdateWorkflowDefinitionRequestRequest

## Example Usage

```typescript
import { UpdateWorkflowDefinitionRequestRequest } from "@flexprice/sdk/sdk/models";

let value: UpdateWorkflowDefinitionRequestRequest = {
  id: "<id>",
  body: {
    definition: {
      "key": "<value>",
      "key1": "<value>",
    },
    name: "<value>",
  },
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `id`                                                                                             | *string*                                                                                         | :heavy_check_mark:                                                                               | Workflow ID                                                                                      |
| `body`                                                                                           | [models.UpdateWorkflowDefinitionRequest](../../sdk/models/update-workflow-definition-request.md) | :heavy_check_mark:                                                                               | Workflow                                                                                         |