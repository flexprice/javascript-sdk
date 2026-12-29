# PortalPlanOption

## Example Usage

```typescript
import { PortalPlanOption } from "@flexprice/sdk/sdk/models";

let value: PortalPlanOption = {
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
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `blockedReason`                                                                  | [models.PlanChangeBlockedReason](../../sdk/models/plan-change-blocked-reason.md) | :heavy_minus_sign:                                                               | N/A                                                                              |
| `changeType`                                                                     | [models.SubscriptionChangeType](../../sdk/models/subscription-change-type.md)    | :heavy_minus_sign:                                                               | N/A                                                                              |
| `isCurrent`                                                                      | *boolean*                                                                        | :heavy_minus_sign:                                                               | N/A                                                                              |
| `plan`                                                                           | [models.PlanSummary](../../sdk/models/plan-summary.md)                           | :heavy_minus_sign:                                                               | N/A                                                                              |
| `prices`                                                                         | [models.PriceResponse](../../sdk/models/price-response.md)[]                     | :heavy_minus_sign:                                                               | N/A                                                                              |
| `tier`                                                                           | *number*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `timing`                                                                         | [models.PlanChangeTiming](../../sdk/models/plan-change-timing.md)                | :heavy_minus_sign:                                                               | N/A                                                                              |