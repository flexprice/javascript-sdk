# RemoveEnvironmentBrandingAssetRequest

## Example Usage

```typescript
import { RemoveEnvironmentBrandingAssetRequest } from "@flexprice/sdk/sdk/models";

let value: RemoveEnvironmentBrandingAssetRequest = {
  id: "<id>",
  asset: "icon",
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                      | *string*                                                                                                  | :heavy_check_mark:                                                                                        | Environment ID                                                                                            |
| `asset`                                                                                                   | [models.RemoveEnvironmentBrandingAssetAsset](../../sdk/models/remove-environment-branding-asset-asset.md) | :heavy_check_mark:                                                                                        | Asset                                                                                                     |