# ExtractionResult

## Example Usage

```typescript
import { ExtractionResult } from "@flexprice/sdk/sdk/models";

let value: ExtractionResult = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `billing`                                                                       | [models.ExtractionBilling](../../sdk/models/extraction-billing.md)              | :heavy_minus_sign:                                                              | N/A                                                                             |
| `charges`                                                                       | [models.ExtractionCharge](../../sdk/models/extraction-charge.md)[]              | :heavy_minus_sign:                                                              | N/A                                                                             |
| `commitments`                                                                   | [models.ExtractionCommitment](../../sdk/models/extraction-commitment.md)[]      | :heavy_minus_sign:                                                              | N/A                                                                             |
| `contractName`                                                                  | [models.ExtractionTerm](../../sdk/models/extraction-term.md)                    | :heavy_minus_sign:                                                              | N/A                                                                             |
| `contractType`                                                                  | [models.ExtractionTerm](../../sdk/models/extraction-term.md)                    | :heavy_minus_sign:                                                              | N/A                                                                             |
| `contractValue`                                                                 | [models.ExtractionTerm](../../sdk/models/extraction-term.md)                    | :heavy_minus_sign:                                                              | N/A                                                                             |
| `credits`                                                                       | [models.ExtractionCredit](../../sdk/models/extraction-credit.md)[]              | :heavy_minus_sign:                                                              | N/A                                                                             |
| `customer`                                                                      | [models.ExtractionCustomer](../../sdk/models/extraction-customer.md)            | :heavy_minus_sign:                                                              | N/A                                                                             |
| `customerMatch`                                                                 | [models.ExtractionCustomerMatch](../../sdk/models/extraction-customer-match.md) | :heavy_minus_sign:                                                              | N/A                                                                             |
| `derived`                                                                       | [models.ExtractionDerived](../../sdk/models/extraction-derived.md)              | :heavy_minus_sign:                                                              | N/A                                                                             |
| `documents`                                                                     | [models.ExtractionDocument](../../sdk/models/extraction-document.md)[]          | :heavy_minus_sign:                                                              | N/A                                                                             |
| `doubts`                                                                        | *string*[]                                                                      | :heavy_minus_sign:                                                              | N/A                                                                             |
| `term`                                                                          | [models.ExtractionContractTerm](../../sdk/models/extraction-contract-term.md)   | :heavy_minus_sign:                                                              | N/A                                                                             |