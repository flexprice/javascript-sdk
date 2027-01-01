# ActivateContractRequestRequest

## Example Usage

```typescript
import { ActivateContractRequestRequest } from "@flexprice/sdk/sdk/models";

let value: ActivateContractRequestRequest = {
  id: "<id>",
  body: {
    termStart: new Date("2025-05-18T16:27:27.267Z"),
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `id`                                                                            | *string*                                                                        | :heavy_check_mark:                                                              | Contract ID                                                                     |
| `body`                                                                          | [models.ActivateContractRequest](../../sdk/models/activate-contract-request.md) | :heavy_check_mark:                                                              | Term start                                                                      |