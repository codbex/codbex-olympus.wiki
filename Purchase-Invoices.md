Purchase Invoice is a document that a person or company receives when they buy something, giving details of price, payment conditions, etc. 

### PurchaseInvoice

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Number        | VARCHAR  | 20     | no    | -     | -    |                                                |
| Date          | DATE     |        | no    | -     | -    |                                                |
| Due           | DATE     |        | -     | -     | -    |                                                |
| Supplier      | INTEGER  |        | no    | -     | yes  | Reference to [Suppliers](Suppliers)            |
| Net           | DOUBLE   |        | -     | yes   | -    | SUM(PurchaseInvoiceItem.Net)                   |
| Currency      | INTEGER  |        | -     | -     | yes  | Reference to [Currency](Currencies)            |
| Gross         | DOUBLE   |        | -     | yes   | -    | SUM(PurchaseInvoiceItem.Gross)                 |
| Discount      | DOUBLE   |        | -     | -     | -    | % Discount                                     |
| Taxes         | DOUBLE   |        | -     | -     | -    | % Taxes (other than VAT)                       |
| VAT           | DOUBLE   |        | -     | yes   | -    | SUM(PurchaseInvoiceItem.Net * %VAT)            |
| Total         | DOUBLE   |        | -     | yes   | -    | Gross - (Gross * Discount / 100) + (Gross * Taxes / 100) + VAT     |
| Conditions    | VARCHAR  | 200    | -     | -     | -    | Conditions about payment                       |
| PaymentMethod | INTEGER  |        | -     | -     | yes  | Reference to [Payment Method](Payment-Methods) |
| SentMethod    | INTEGER  |        | -     | -     | yes  | Reference to [Sent Method](Sent-Methods)       |
| Status        | INTEGER  |        | -     | -     | yes  | Reference to [Invoice Status](Invoice-Status)  |
| Document      | VARCHAR  | 200    | -     | -     | -    | Link to the scanned copy of the document       |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Supplier.Name/Number/Date/Amount               |
| UUID          | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference     | VARCHAR  | 36     | -     | -     | -    | Reference via UUID to the PurchaseOrder        |

#### Custom Actions

* Print

### PurchaseInvoiceItem

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                                          |
| ---------------- | -------- | ------ | ----- | ----- | ---- | -------------------------------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                                      |
| PurchaseInvoice  | INTEGER  |        | no    | -     | yes  | Reference to [Purchase Invoice](Purchase-Invoices#purchaseinvoice)   |
| Name             | VARCHAR  | 2000   | no    | -     | -    | Free text representing Product/Service                               |
| Quantity         | DOUBLE   |        | no    | -     | -    |                                                                      |
| UoM              | INTEGER  |        | no    | -     | yes  | Reference to [UoM](UoM)                                              |
| Price            | DOUBLE   |        | no    | -     | -    |                                                                      |
| Net              | DOUBLE   |        | -     | yes   | -    | Quantity * Price                                                     |
| VAT              | DOUBLE   |        | -     | -     | -    | Net * 0.2(depends of the country, for now 20% VAT                    |
| Gross            | DOUBLE   |        | -     | yes   | -    | Net + VAT                                                            |

### PurchaseInvoicePaymentEntry

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                                          |
| ---------------- | -------- | ------ | ----- | ----- | ---- | -------------------------------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                                      |
| PurchaseInvoice  | INTEGER  |        | no    | -     | yes  | Reference to [Purchase Invoice](Purchase-Invoices#purchaseinvoice)  |
| PaymentEntry     | INTEGER  |        | no    | -     | yes  | Reference to [Payments Entry](Payment-Entries#paymententry)                             |
| Amount           | DOUBLE   |        | -     | -     | -    | Amount from the payment assigned to this invoice                     |
