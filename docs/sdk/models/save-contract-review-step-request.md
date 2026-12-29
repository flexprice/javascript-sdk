# SaveContractReviewStepRequest

## Example Usage

```typescript
import { SaveContractReviewStepRequest } from "@flexprice/sdk/sdk/models";

let value: SaveContractReviewStepRequest = {
  id: "<id>",
  step: "revenue",
  body: {},
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `id`                                                                                 | *string*                                                                             | :heavy_check_mark:                                                                   | Contract ID                                                                          |
| `step`                                                                               | [models.Step](../../sdk/models/step.md)                                              | :heavy_check_mark:                                                                   | Review step                                                                          |
| `body`                                                                               | [models.SaveContractReviewRequest](../../sdk/models/save-contract-review-request.md) | :heavy_check_mark:                                                                   | Step edits                                                                           |