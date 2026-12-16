# MatchClassification

## Example Usage

```typescript
import { MatchClassification } from "@flexprice/sdk/sdk/models";

let value: MatchClassification = "multiple_invoices";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"exact_match" | "partial_payment" | "multiple_invoices" | "overpayment" | "likely_match" | "ambiguous_match" | "unknown_customer" | "customer_unclear" | "no_matching_invoice" | "double_payment" | "currency_mismatch" | "not_customer_payment" | "suggestion_failed" | Unrecognized<string>
```