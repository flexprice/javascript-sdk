# ComputeInvoiceRequest

## Example Usage

```typescript
import { ComputeInvoiceRequest } from "@flexprice/sdk/sdk/models";

let value: ComputeInvoiceRequest = {
  id: "<id>",
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `id`                                                                                    | *string*                                                                                | :heavy_check_mark:                                                                      | Invoice ID                                                                              |
| `sync`                                                                                  | *boolean*                                                                               | :heavy_minus_sign:                                                                      | Compute within the request and return the invoice (default: false, runs asynchronously) |