# ContractValidation

## Example Usage

```typescript
import { ContractValidation } from "@flexprice/sdk/sdk/models";

let value: ContractValidation = {};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `message`                                                                              | *string*                                                                               | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `path`                                                                                 | *string*                                                                               | :heavy_minus_sign:                                                                     | Path is the term it is about, e.g. charges[0].amount, or the product, e.g. charges[0]. |
| `stage`                                                                                | [models.Stage](../../sdk/models/stage.md)                                              | :heavy_minus_sign:                                                                     | Stage is the review stage that fixes it.                                               |
| `type`                                                                                 | [models.ContractValidationType](../../sdk/models/contract-validation-type.md)          | :heavy_minus_sign:                                                                     | N/A                                                                                    |