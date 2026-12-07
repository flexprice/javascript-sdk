# Recognition

Recognition is straight_line (over ServiceDuration, or from ServiceStart to ServiceEnd) or point_in_time
(on DeliveryDate).

## Example Usage

```typescript
import { Recognition } from "@flexprice/sdk/sdk/models";

let value: Recognition = "straight_line";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"straight_line" | "point_in_time" | Unrecognized<string>
```