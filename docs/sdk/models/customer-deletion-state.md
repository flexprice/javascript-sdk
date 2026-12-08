# CustomerDeletionState

## Example Usage

```typescript
import { CustomerDeletionState } from "@flexprice/sdk/sdk/models";

let value: CustomerDeletionState = "cancelled";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending_suppression" | "suppressed" | "redacting" | "completed" | "failed" | "cancelled" | Unrecognized<string>
```