# CompleteContractDraftRequest

## Example Usage

```typescript
import { CompleteContractDraftRequest } from "@flexprice/sdk/sdk/models";

let value: CompleteContractDraftRequest = {
  id: "<id>",
  body: {
    charges: [
      {
        billingTerms: [
          {
            kind: "recurring",
            valueType: "fixed",
          },
        ],
      },
    ],
    currency: "North Korean Won",
    termEnd: new Date("2025-10-29T03:19:17.743Z"),
    termStart: new Date("2024-08-26T06:57:49.256Z"),
    timezone: "America/Menominee",
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `id`                                                                      | *string*                                                                  | :heavy_check_mark:                                                        | Contract ID                                                               |
| `body`                                                                    | [models.CompleteDraftRequest](../../sdk/models/complete-draft-request.md) | :heavy_check_mark:                                                        | Customer, products, charges, performance obligations and activation       |