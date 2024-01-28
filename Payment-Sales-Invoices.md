Payment by Sales Invoice is a document to prove that an amount of money is paid by a given Sales Invoice.

### PaymentSalesInvoice

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ---------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                |
| SalesInvoice     | INTEGER  |        | no    | -     | yes  | Reference to [Sales Invoice](Sales-Invoices#salesinvoice)   |
| Date             | DATE     |        | no    | -     | -    |                                                |
| Valor            | DATE     |        | no    | -     | -    |                                                |
| Amount           | DOUBLE   |        | no    | -     | -    |                                                |
| Currency         | INTEGER  |        | no    | -     | yes  | Reference to [Currency](Currencies)            |
| Reason           | VARCHAR  | 100    | -     | -     | -    |                                                |
| Description      | VARCHAR  | 100    | -     | -     | -    |                                                |
| UUID             | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference        | VARCHAR  | 36     | no    | -     | -    | Reference via UUID of the source document      |

#### Actions

* Print
* Reconcile

#### Triggers

* PaymentEntry is to be created
* SalesInvoicePaymentEntry is to be created
