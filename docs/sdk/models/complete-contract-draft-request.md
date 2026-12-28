# CompleteContractDraftRequest

## Example Usage

```typescript
import { CompleteContractDraftRequest } from "@flexprice/sdk/sdk/models";

let value: CompleteContractDraftRequest = {
  id: "<id>",
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `id`                                                                                              | *string*                                                                                          | :heavy_check_mark:                                                                                | Contract ID                                                                                       |
| `body`                                                                                            | [models.CompleteDraftRequest](../../sdk/models/complete-draft-request.md)                         | :heavy_minus_sign:                                                                                | Customer, products, charges, performance obligations and activation. Omit to use the saved review |