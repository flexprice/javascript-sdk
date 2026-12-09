# DataType

## Example Usage

```typescript
import { DataType } from "@flexprice/sdk/sdk/models";

let value: DataType = "array";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"string" | "number" | "date" | "array" | Unrecognized<string>
```