# PreviewCustomerPortalPlanChangeRequest

## Example Usage

```typescript
import { PreviewCustomerPortalPlanChangeRequest } from "@flexprice/sdk/sdk/models";

let value: PreviewCustomerPortalPlanChangeRequest = {
  xSessionToken: "<value>",
  id: "<id>",
  body: {
    targetPlanId: "<id>",
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `xSessionToken`                                                                  | *string*                                                                         | :heavy_check_mark:                                                               | Customer portal session token                                                    |
| `id`                                                                             | *string*                                                                         | :heavy_check_mark:                                                               | Subscription ID                                                                  |
| `body`                                                                           | [models.PortalPlanChangeRequest](../../sdk/models/portal-plan-change-request.md) | :heavy_check_mark:                                                               | Plan change preview request                                                      |