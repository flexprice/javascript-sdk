# CreatePOBRequest

## Example Usage

```typescript
import { CreatePOBRequest } from "@flexprice/sdk/sdk/models";

let value: CreatePOBRequest = {
  name: "<value>",
  recognitionMethod: "as_consumed",
  serviceStart: new Date("2025-02-03T09:11:46.573Z"),
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `allocatedAmount`                                                                                      | *string*                                                                                               | :heavy_minus_sign:                                                                                     | N/A                                                                                                    |
| `name`                                                                                                 | *string*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `productId`                                                                                            | *string*                                                                                               | :heavy_minus_sign:                                                                                     | N/A                                                                                                    |
| `productLookupKey`                                                                                     | *string*                                                                                               | :heavy_minus_sign:                                                                                     | N/A                                                                                                    |
| `recognitionMethod`                                                                                    | [models.RecognitionMethod](../../sdk/models/recognition-method.md)                                     | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `serviceEnd`                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)          | :heavy_minus_sign:                                                                                     | ServiceEnd is required except for point_in_time, which is delivered on its service_start when omitted. |
| `serviceStart`                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)          | :heavy_check_mark:                                                                                     | N/A                                                                                                    |