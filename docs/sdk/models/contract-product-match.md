# ContractProductMatch

## Example Usage

```typescript
import { ContractProductMatch } from "@flexprice/sdk/sdk/models";

let value: ContractProductMatch = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `candidates`                                                                        | [models.ContractProductCandidate](../../sdk/models/contract-product-candidate.md)[] | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `productId`                                                                         | *string*                                                                            | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `status`                                                                            | *string*                                                                            | :heavy_minus_sign:                                                                  | Status is matched, possible, new or unavailable.                                    |