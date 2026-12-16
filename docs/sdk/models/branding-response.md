# BrandingResponse

## Example Usage

```typescript
import { BrandingResponse } from "@flexprice/sdk/sdk/models";

let value: BrandingResponse = {};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `iconUrl`                                                                             | *string*                                                                              | :heavy_minus_sign:                                                                    | IconURL is omitted when no icon is uploaded or the deployment has no assets.base_url. |
| `logoUrl`                                                                             | *string*                                                                              | :heavy_minus_sign:                                                                    | LogoURL is omitted when no logo is uploaded or the deployment has no assets.base_url. |