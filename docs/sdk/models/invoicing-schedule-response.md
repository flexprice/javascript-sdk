# InvoicingScheduleResponse

## Example Usage

```typescript
import { InvoicingScheduleResponse } from "@flexprice/sdk/sdk/models";

let value: InvoicingScheduleResponse = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `months`                                                                        | [models.InvoicingScheduleMonth](../../sdk/models/invoicing-schedule-month.md)[] | :heavy_minus_sign:                                                              | one per requested period, in order                                              |