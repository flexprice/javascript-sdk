# Metric

## Example Usage

```typescript
import { Metric } from "@flexprice/sdk/sdk/models";

let value: Metric = "payments";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"usage_quantity" | "event_count" | "events_volume" | "invoice_total" | "product_billing" | "total_receivables" | "receivables_aging" | "days_to_pay" | "arpu" | "arpu_paid" | "credit_consumption" | "credit_topups" | "net_billing" | "active_customers" | "checkout_sessions" | "checkout_conversion_rate" | "payments" | "payment_volume" | "payments_collected" | "payment_failures" | "refunds" | Unrecognized<string>
```