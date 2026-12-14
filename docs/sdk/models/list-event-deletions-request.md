# ListEventDeletionsRequest

## Example Usage

```typescript
import { ListEventDeletionsRequest } from "@flexprice/sdk/sdk/models";

let value: ListEventDeletionsRequest = {};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `status`                                                                           | [models.ListEventDeletionsStatus](../../sdk/models/list-event-deletions-status.md) | :heavy_minus_sign:                                                                 | Filter by status                                                                   |
| `externalCustomerId`                                                               | *string*                                                                           | :heavy_minus_sign:                                                                 | Requests that include this customer                                                |
| `featureIds`                                                                       | *string*[]                                                                         | :heavy_minus_sign:                                                                 | Requests scoped to any of these features (max 100)                                 |
| `startTime`                                                                        | *string*                                                                           | :heavy_minus_sign:                                                                 | Requests started at or after this time (RFC3339)                                   |
| `endTime`                                                                          | *string*                                                                           | :heavy_minus_sign:                                                                 | Requests started before this time (RFC3339)                                        |
| `limit`                                                                            | *number*                                                                           | :heavy_minus_sign:                                                                 | Page size (default 50, max 100)                                                    |
| `offset`                                                                           | *number*                                                                           | :heavy_minus_sign:                                                                 | Page offset                                                                        |