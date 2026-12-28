# ProductReferences

## Example Usage

```typescript
import { ProductReferences } from "@flexprice/sdk/sdk/models";

let value: ProductReferences = {
  addonPrices: {
    items: [
      {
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
    ],
  },
  features: {
    items: [
      {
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
    ],
  },
  planPrices: {
    items: [
      {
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
    ],
  },
  subscriptionPrices: {
    items: [
      {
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
    ],
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `addonPrices`                                                                   | [models.ListPricesResponse](../../sdk/models/list-prices-response.md)           | :heavy_minus_sign:                                                              | N/A                                                                             |
| `commitments`                                                                   | [models.ListCommitmentsResponse](../../sdk/models/list-commitments-response.md) | :heavy_minus_sign:                                                              | N/A                                                                             |
| `contracts`                                                                     | [models.ListContractsResponse](../../sdk/models/list-contracts-response.md)     | :heavy_minus_sign:                                                              | N/A                                                                             |
| `features`                                                                      | [models.ListFeaturesResponse](../../sdk/models/list-features-response.md)       | :heavy_minus_sign:                                                              | N/A                                                                             |
| `planPrices`                                                                    | [models.ListPricesResponse](../../sdk/models/list-prices-response.md)           | :heavy_minus_sign:                                                              | N/A                                                                             |
| `subscriptionPrices`                                                            | [models.ListPricesResponse](../../sdk/models/list-prices-response.md)           | :heavy_minus_sign:                                                              | N/A                                                                             |