# GetRevenueRecognitionRequest

## Example Usage

```typescript
import { GetRevenueRecognitionRequest } from "@flexprice/sdk/sdk/models";

let value: GetRevenueRecognitionRequest = {
  workflowId: "<id>",
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `workflowId`                                                                | *string*                                                                    | :heavy_check_mark:                                                          | Workflow ID returned when the run started                                   |
| `runId`                                                                     | *string*                                                                    | :heavy_minus_sign:                                                          | Run ID returned when the run started; omit for the workflow ID's latest run |