# ScheduledTaskCapabilitiesResponse

## Example Usage

```typescript
import { ScheduledTaskCapabilitiesResponse } from "@flexprice/sdk/sdk/models";

let value: ScheduledTaskCapabilitiesResponse = {};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `customerFilter`                                                            | *boolean*                                                                   | :heavy_minus_sign:                                                          | CustomerFilter is true when customer_filter exports are enabled.            |
| `email`                                                                     | [models.ExportEmailCapability](../../sdk/models/export-email-capability.md) | :heavy_minus_sign:                                                          | N/A                                                                         |
| `multiDestination`                                                          | *boolean*                                                                   | :heavy_minus_sign:                                                          | MultiDestination enables several destinations.                              |