# ActivateSubscriptionRequest

## Example Usage

```typescript
import { ActivateSubscriptionRequest } from "@flexprice/sdk/sdk/models";

let value: ActivateSubscriptionRequest = {
  id: "<id>",
  body: {
    startDate: new Date("2027-06-29T10:13:31.697Z"),
  },
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *string*                                                                                           | :heavy_check_mark:                                                                                 | Subscription ID                                                                                    |
| `body`                                                                                             | [models.ActivateDraftSubscriptionRequest](../../sdk/models/activate-draft-subscription-request.md) | :heavy_check_mark:                                                                                 | Activate Draft Subscription Request                                                                |