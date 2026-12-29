# PortalPlanOptionsResponse

## Example Usage

```typescript
import { PortalPlanOptionsResponse } from "@flexprice/sdk/sdk/models";

let value: PortalPlanOptionsResponse = {
  options: [
    {
      prices: [
        {
          addon: {},
          meter: {
            createdAt: new Date("2024-03-20T15:04:05Z"),
            eventName: "api_request",
            id: "550e8400-e29b-41d4-a716-446655440000",
            name: "API Usage Meter",
            status: "published",
            tenantId: "tenant123",
            updatedAt: new Date("2024-03-20T15:04:05Z"),
          },
          plan: {},
        },
      ],
    },
  ],
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `currentPlanId`                                                                      | *string*                                                                             | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `options`                                                                            | [models.PortalPlanOption](../../sdk/models/portal-plan-option.md)[]                  | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `scheduledChange`                                                                    | [models.PortalScheduledPlanChange](../../sdk/models/portal-scheduled-plan-change.md) | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `subscriptionId`                                                                     | *string*                                                                             | :heavy_minus_sign:                                                                   | N/A                                                                                  |