# WebhookEventName

## Example Usage

```typescript
import { WebhookEventName } from "@flexprice/sdk/sdk/models";

let value: WebhookEventName = "subscription.activated";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"subscription.created" | "subscription.draft.created" | "subscription.activated" | "subscription.updated" | "subscription.paused" | "subscription.cancelled" | "subscription.resumed" | "subscription.plan_changed" | "subscription.phase.created" | "subscription.phase.updated" | "subscription.phase.deleted" | "feature.created" | "feature.updated" | "feature.deleted" | "feature.wallet_balance.alert" | "entitlement.created" | "entitlement.updated" | "entitlement.deleted" | "commitment.created" | "commitment.updated" | "commitment.terminated" | "workflow_run.completed" | "workflow_run.failed" | "billing_terms.created" | "billing_terms.updated" | "billing_instalment.created" | "billing_instalment.updated" | "billing_instalment.cancelled" | "billing_instalment.invoiced" | "wallet.created" | "wallet.updated" | "wallet.terminated" | "wallet.transaction.created" | "wallet.transaction.updated" | "payment.created" | "payment.updated" | "payment.failed" | "payment.attempt.failed" | "payment.attempt.succeeded" | "payment.success" | "payment.pending" | "refund.created" | "refund.succeeded" | "refund.failed" | "customer.created" | "customer.updated" | "customer.deleted" | "invoice.update.finalized" | "invoice.update.payment" | "invoice.update.voided" | "invoice.update" | "invoice.payment.overdue" | "invoice.payment.failed" | "invoice.sync.success" | "invoice.sync.failed" | "wallet.credit_balance.dropped" | "wallet.credit_balance.recovered" | "wallet.ongoing_balance.dropped" | "wallet.ongoing_balance.recovered" | "wallet.ongoing_balance.updated" | "subscription.spend.threshold_reached" | "subscription.spend.threshold_recovered" | "subscription.line_item_spend.threshold_reached" | "subscription.line_item_spend.threshold_recovered" | "subscription.group_spend.threshold_reached" | "subscription.group_spend.threshold_recovered" | "entitlement.grant.exhausted" | "subscription.renewal.due" | "invoice.communication.triggered" | "credit_note.created" | "credit_note.updated" | "checkout.session.initiated" | "checkout.session.completed" | "checkout.session.failed" | "checkout.session.expired" | "checkout.session.cancelled" | "mandate.confirmed" | "mandate.rejected" | "mandate.cancelled" | "mandate.setup_attempt_failed" | "mandate.setup_expired" | "event.rejected" | "marketplace.usage_report.failed" | "marketplace.usage_report.succeeded" | "marketplace.connection.auth_failed" | "marketplace.usage_flush.completed" | "marketplace.usage_flush.failed" | "price_sync.completed" | "price.product_changed" | Unrecognized<string>
```