# EventDeletionStep

## Example Usage

```typescript
import { EventDeletionStep } from "@flexprice/sdk/sdk/models";

let value: EventDeletionStep = "RECHECKING";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"WAITING" | "RECORDING" | "DELETING_METER_USAGE" | "DELETING_EVENTS" | "VERIFYING" | "RECOMPUTING" | "COMPLETING" | "RECHECKING" | "DONE" | Unrecognized<string>
```