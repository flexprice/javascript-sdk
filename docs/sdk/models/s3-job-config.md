# S3JobConfig

## Example Usage

```typescript
import { S3JobConfig } from "@flexprice/sdk/sdk/models";

let value: S3JobConfig = {};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `bucket`                                                                  | *string*                                                                  | :heavy_minus_sign:                                                        | Bucket name.                                                              |
| `compression`                                                             | [models.S3CompressionType](../../sdk/models/s3-compression-type.md)       | :heavy_minus_sign:                                                        | N/A                                                                       |
| `encryption`                                                              | [models.S3EncryptionType](../../sdk/models/s3-encryption-type.md)         | :heavy_minus_sign:                                                        | N/A                                                                       |
| `endpointUrl`                                                             | *string*                                                                  | :heavy_minus_sign:                                                        | Public https S3-compatible endpoint.                                      |
| `exportMetadataFields`                                                    | [models.ExportMetadataField](../../sdk/models/export-metadata-field.md)[] | :heavy_minus_sign:                                                        | Optional user-selected metadata columns                                   |
| `keyPrefix`                                                               | *string*                                                                  | :heavy_minus_sign:                                                        | Optional object key prefix.                                               |
| `provider`                                                                | [models.SecretProvider](../../sdk/models/secret-provider.md)              | :heavy_minus_sign:                                                        | N/A                                                                       |
| `region`                                                                  | *string*                                                                  | :heavy_minus_sign:                                                        | Cloud region, e.g. us-west-2.                                             |
| `usePathStyle`                                                            | *boolean*                                                                 | :heavy_minus_sign:                                                        | Path-style addressing, needed for MinIO.                                  |