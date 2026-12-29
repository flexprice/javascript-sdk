# PortalPlanChangeResponse

## Example Usage

```typescript
import { PortalPlanChangeResponse } from "@flexprice/sdk/sdk/models";

let value: PortalPlanChangeResponse = {
  changedResources: {
    invoices: [
      {
        invoice: {
          subscription: {
            couponAssociations: [
              {
                subscriptionLineItem: {
                  price: {
                    addon: {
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
                },
              },
            ],
            entitlements: [
              {
                feature: {
                  meter: {
                    createdAt: new Date("2024-03-20T15:04:05Z"),
                    eventName: "api_request",
                    id: "550e8400-e29b-41d4-a716-446655440000",
                    name: "API Usage Meter",
                    status: "published",
                    tenantId: "tenant123",
                    updatedAt: new Date("2024-03-20T15:04:05Z"),
                  },
                },
              },
            ],
            latestInvoice: {
              subscription: {
                couponAssociations: [
                  {
                    subscriptionLineItem: {
                      price: {
                        addon: {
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
                    },
                  },
                ],
                entitlements: [
                  {
                    feature: {
                      meter: {
                        createdAt: new Date("2024-03-20T15:04:05Z"),
                        eventName: "api_request",
                        id: "550e8400-e29b-41d4-a716-446655440000",
                        name: "API Usage Meter",
                        status: "published",
                        tenantId: "tenant123",
                        updatedAt: new Date("2024-03-20T15:04:05Z"),
                      },
                    },
                  },
                ],
                plan: {},
              },
            },
            plan: {},
          },
        },
      },
    ],
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `changeType`                                                                                  | [models.SubscriptionChangeType](../../sdk/models/subscription-change-type.md)                 | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `changedResources`                                                                            | [models.ChangedResources](../../sdk/models/changed-resources.md)                              | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `checkoutSession`                                                                             | [models.PortalCheckoutSessionResponse](../../sdk/models/portal-checkout-session-response.md)  | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `effectiveAt`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `fromPlan`                                                                                    | [models.PlanSummary](../../sdk/models/plan-summary.md)                                        | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `isScheduled`                                                                                 | *boolean*                                                                                     | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `removedAddons`                                                                               | [models.PortalRemovedAddon](../../sdk/models/portal-removed-addon.md)[]                       | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `scheduleId`                                                                                  | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `scheduledAt`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `timing`                                                                                      | [models.PlanChangeTiming](../../sdk/models/plan-change-timing.md)                             | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `toPlan`                                                                                      | [models.PlanSummary](../../sdk/models/plan-summary.md)                                        | :heavy_minus_sign:                                                                            | N/A                                                                                           |