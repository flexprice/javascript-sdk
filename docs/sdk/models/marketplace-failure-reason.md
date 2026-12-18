# MarketplaceFailureReason

## Example Usage

```typescript
import { MarketplaceFailureReason } from "@flexprice/sdk/sdk/models";

let value: MarketplaceFailureReason = "flush_failed";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"auth_failed" | "connection_unavailable" | "missing_mapping" | "invalid_quantity" | "provider_error" | "flush_failed" | Unrecognized<string>
```