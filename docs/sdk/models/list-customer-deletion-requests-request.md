# ListCustomerDeletionRequestsRequest

## Example Usage

```typescript
import { ListCustomerDeletionRequestsRequest } from "@flexprice/sdk/sdk/models";

let value: ListCustomerDeletionRequestsRequest = {};
```

## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `states`                                                | *string*[]                                              | :heavy_minus_sign:                                      | Filter by deletion state                                |
| `customerIds`                                           | *string*[]                                              | :heavy_minus_sign:                                      | Filter by customer IDs                                  |
| `subjectRef`                                            | *string*                                                | :heavy_minus_sign:                                      | Filter by subject reference                             |
| `startTime`                                             | *string*                                                | :heavy_minus_sign:                                      | Requested at or after (RFC3339)                         |
| `endTime`                                               | *string*                                                | :heavy_minus_sign:                                      | Requested at or before (RFC3339)                        |
| `limit`                                                 | *number*                                                | :heavy_minus_sign:                                      | Page size                                               |
| `offset`                                                | *number*                                                | :heavy_minus_sign:                                      | Page offset                                             |
| `sort`                                                  | *string*                                                | :heavy_minus_sign:                                      | Sort field: created_at, updated_at, requested_at, state |
| `order`                                                 | *string*                                                | :heavy_minus_sign:                                      | Sort order: asc or desc                                 |