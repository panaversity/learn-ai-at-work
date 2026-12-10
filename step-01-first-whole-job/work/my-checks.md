# Payment checks

AI checked five payments from last week against the invoice and customer lists. Here is what it found:

- **PAY-9035:** This payment is only part of the bill. It is $50.49, but Bluebell Tea House still owes $100.99 on invoice INV-4247. That leaves $50.50 unpaid.
- **PAY-9036:** This payment is $120.00 more than the bill. Station Square Kiosks' invoice INV-4242 is $281.05, but the payment is $401.05.
- **PAY-9039:** This may be a duplicate payment. It is $792.45 for Sunny Side Diner's invoice INV-4215, just like payment PAY-9001, which has the same payer, invoice reference and amount.
- **PAY-9040:** The invoice it names is already marked paid. Quarry Lane Café's invoice INV-4122 is $152.91 and shows $152.91 paid. PAY-9040 is another $152.91 payment for it.
- **PAY-9042:** It could not find the invoice it names. The payment says INV-9999, but that invoice number is not in the invoice list.

**Files checked:** `copperleaf/payments-week-44.csv`, `copperleaf/invoices.csv` and `copperleaf/customers.csv`.

