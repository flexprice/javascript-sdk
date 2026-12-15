# GetStatementImportProgressRequest

## Example Usage

```typescript
import { GetStatementImportProgressRequest } from "@flexprice/sdk/sdk/models";

let value: GetStatementImportProgressRequest = {
  fileSha256: "<value>",
};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `fileSha256`                                     | *string*                                         | :heavy_check_mark:                               | The file's file_sha256, from the import response |