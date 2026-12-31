# ReminderEmailExtras

## Example Usage

```typescript
import { ReminderEmailExtras } from "@flexprice/sdk/sdk/models";

let value: ReminderEmailExtras = {};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `attachPdf`                                                                                        | *boolean*                                                                                          | :heavy_minus_sign:                                                                                 | AttachPDF is the environment's setting; a PDF that cannot be produced when sending is left out.    |
| `invoiceId`                                                                                        | *string*                                                                                           | :heavy_minus_sign:                                                                                 | N/A                                                                                                |
| `invoiceUrl`                                                                                       | *string*                                                                                           | :heavy_minus_sign:                                                                                 | InvoiceURL is the hosted invoice the email's button opens; empty when this deployment serves none. |