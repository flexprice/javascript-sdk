# UpdateApiKeyRequestRequest

## Example Usage

```typescript
import { UpdateApiKeyRequestRequest } from "@flexprice/sdk/sdk/models";

let value: UpdateApiKeyRequestRequest = {
  id: "<id>",
  body: {
    allowedCidrs: [
      "<value 1>",
    ],
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `id`                                                                     | *string*                                                                 | :heavy_check_mark:                                                       | API key ID                                                               |
| `body`                                                                   | [models.UpdateAPIKeyRequest](../../sdk/models/update-api-key-request.md) | :heavy_check_mark:                                                       | API key update request                                                   |