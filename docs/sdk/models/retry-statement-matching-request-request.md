# RetryStatementMatchingRequestRequest

## Example Usage

```typescript
import { RetryStatementMatchingRequestRequest } from "@flexprice/sdk/sdk/models";

let value: RetryStatementMatchingRequestRequest = {
  fileSha256: "<value>",
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `fileSha256`                                                                                 | *string*                                                                                     | :heavy_check_mark:                                                                           | The file's file_sha256, from the import response                                             |
| `body`                                                                                       | [models.RetryStatementMatchingRequest](../../sdk/models/retry-statement-matching-request.md) | :heavy_minus_sign:                                                                           | all_pending: match again every pending line no person handled                                |