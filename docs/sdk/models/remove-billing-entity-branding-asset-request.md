# RemoveBillingEntityBrandingAssetRequest

## Example Usage

```typescript
import { RemoveBillingEntityBrandingAssetRequest } from "@flexprice/sdk/sdk/models";

let value: RemoveBillingEntityBrandingAssetRequest = {
  id: "<id>",
  asset: "icon",
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                           | *string*                                                                                                       | :heavy_check_mark:                                                                                             | Billing entity ID                                                                                              |
| `asset`                                                                                                        | [models.RemoveBillingEntityBrandingAssetAsset](../../sdk/models/remove-billing-entity-branding-asset-asset.md) | :heavy_check_mark:                                                                                             | Asset                                                                                                          |