# GetProductRequest

## Example Usage

```typescript
import { GetProductRequest } from "@flexprice/sdk/sdk/models";

let value: GetProductRequest = {
  id: "<id>",
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `id`                                               | *string*                                           | :heavy_check_mark:                                 | Product ID                                         |
| `expand`                                           | *string*                                           | :heavy_minus_sign:                                 | Set to references to include what uses the product |