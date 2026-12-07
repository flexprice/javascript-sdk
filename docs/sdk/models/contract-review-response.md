# ContractReviewResponse

## Example Usage

```typescript
import { ContractReviewResponse } from "@flexprice/sdk/sdk/models";

let value: ContractReviewResponse = {};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `confirmed`                                                                                 | *string*[]                                                                                  | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `contractId`                                                                                | *string*                                                                                    | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `customer`                                                                                  | [models.ContractReviewCustomer](../../sdk/models/contract-review-customer.md)               | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `edited`                                                                                    | *string*[]                                                                                  | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `productMatches`                                                                            | Record<string, [models.ContractProductMatch](../../sdk/models/contract-product-match.md)>   | :heavy_minus_sign:                                                                          | ProductMatches suggests existing products for every charge, by charge path.                 |
| `products`                                                                                  | Record<string, [models.ContractReviewProduct](../../sdk/models/contract-review-product.md)> | :heavy_minus_sign:                                                                          | Products holds the saved product decisions by charge path.                                  |
| `promises`                                                                                  | [models.ContractReviewPromise](../../sdk/models/contract-review-promise.md)[]               | :heavy_minus_sign:                                                                          | Promises are the performance obligations: the saved ones, or one per charge until saved.    |
| `result`                                                                                    | [models.ExtractionResult](../../sdk/models/extraction-result.md)                            | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `suggestedPromises`                                                                         | [models.ContractReviewPromise](../../sdk/models/contract-review-promise.md)[]               | :heavy_minus_sign:                                                                          | SuggestedPromises are Ferry AI's promises, one per charge, whatever has been saved.         |