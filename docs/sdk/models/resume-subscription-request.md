# ResumeSubscriptionRequest

Resumes a paused subscription now. No invoice is raised: the period's invoice carries on and is billed at the period end.

## Example Usage

```typescript
import { ResumeSubscriptionRequest } from "@flexprice/sdk/sdk/models";

let value: ResumeSubscriptionRequest = {};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `metadata`                                                      | Record<string, *string*>                                        | :heavy_minus_sign:                                              | Metadata merged into the pause<br/>@Example {"resumed_by": "admin"} |