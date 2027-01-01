# ChangePlanParams

## Example Usage

```typescript
import { ChangePlanParams } from "@flexprice/sdk/sdk/models";

let value: ChangePlanParams = {
  addonBehaviour: "add",
  effectiveAt: new Date("2026-09-02T11:55:27.163Z"),
  fromPlanId: "<id>",
  lineItemIdsByPriceId: {
    "key": "<id>",
    "key1": "<id>",
    "key2": "<id>",
  },
  onPendingSchedule: "supersede",
  subscriptionId: "<id>",
  targetPlanId: "<id>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `addonBehaviour`                                                                              | [models.EntityChangeBehaviour](../../sdk/models/entity-change-behaviour.md)                   | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `addonOverrides`                                                                              | Record<string, [models.EntityChangeBehaviour](../../sdk/models/entity-change-behaviour.md)>   | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `closingLineItemIds`                                                                          | *string*[]                                                                                    | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `effectiveAt`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `fromPlanId`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lineItemIdsByPriceId`                                                                        | Record<string, *string*>                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `onPendingSchedule`                                                                           | [models.OnPendingSchedulePolicy](../../sdk/models/on-pending-schedule-policy.md)              | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `subscriptionId`                                                                              | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `targetPlanId`                                                                                | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |