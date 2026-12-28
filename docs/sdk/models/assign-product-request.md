# AssignProductRequest

## Example Usage

```typescript
import { AssignProductRequest } from "@flexprice/sdk/sdk/models";

let value: AssignProductRequest = {
  id: "<id>",
  body: {},
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `id`                                                                    | *string*                                                                | :heavy_check_mark:                                                      | Product ID                                                              |
| `body`                                                                  | [models.ProductItemsRequest](../../sdk/models/product-items-request.md) | :heavy_check_mark:                                                      | Items                                                                   |