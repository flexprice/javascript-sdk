# SubModifyMarkupParams

## Example Usage

```typescript
import { SubModifyMarkupParams } from "@flexprice/sdk/sdk/models";

let value: SubModifyMarkupParams = {
  action: "set",
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `action`                                                                                     | [models.SubModifyMarkupAction](../../sdk/models/sub-modify-markup-action.md)                 | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `changeAt`                                                                                   | [models.ScheduleType](../../sdk/models/schedule-type.md)                                     | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `markupPercent`                                                                              | *string*                                                                                     | :heavy_minus_sign:                                                                           | Required for the set action. Greater than 0 and at most 1000, with at most 2 decimal places. |