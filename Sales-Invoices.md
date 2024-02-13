Sales Invoice is a document sent to a customer with a list of products or services they have bought and their prices, any sales tax, the total amount, and the date before which the customer must pay.

### SalesInvoice

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Number        | VARCHAR  | 20     | no    | -     | -    |                                                |
| Date          | DATE     |        | no    | -     | -    |                                                |
| Due           | DATE     |        | -     | -     | -    |                                                |
| Customer      | INTEGER  |        | no    | -     | yes  | Reference to [Customer](Customers)             |
| Net           | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.Net)                      |
| Currency      | INTEGER  |        | -     | -     | yes  | Reference to [Currency](Currencies)            |
| Gross         | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.Gross)                    |
| Discount      | DOUBLE   |        | -     | -     | -    | % Discount                                     |
| Taxes         | DOUBLE   |        | -     | -     | -    | % Taxes (other than VAT)                       |
| VAT           | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.VAT) - %Discount          |
| Total         | DOUBLE   |        | -     | yes   | -    | (Gross - Gross * %Discount) + %Taxes + VAT     |
| Conditions    | VARCHAR  | 200    | -     | -     | -    | Conditions about payment                       |
| PaymentMethod | INTEGER  |        | -     | -     | yes  | Reference to [Payment Method](Payment-Methods) |
| SentMethod    | INTEGER  |        | -     | -     | yes  | Reference to [Sent Method](Sent-Methods)       |
| Status        | INTEGER  |        | -     | -     | yes  | Reference to [Invoice Status](Invoice-Status)  |
| Operator      | INTEGER  |        | -     | -     | yes  | Reference to [Employees](Employees)            |
| Document      | VARCHAR  | 200    | -     | -     | -    | Link to the scanned copy of the document       |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Customer.Name/Number/Date/Total                |
| UUID          | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference     | VARCHAR  | 36     | -     | -     | -    | Reference via UUID to the SalesOrder/WorkOrder |

#### Custom Actions

* Print

### SalesInvoiceItem

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| SalesInvoice  | INTEGER  |        | no    | -     | yes  | Reference to [Sales Invoice](Sales-Invoices#salesinvoice)   |
| Name          | VARCHAR  | 2000   | no    | -     | -    | Free text representing Product/Service                      |
| Product       | INTEGER  |        | no    | -     | yes  | Reference to [Sales Invoice](Sales-Invoices#salesinvoice)   |
| Quantity      | DOUBLE   |        | no    | -     | -    |                                                             |
| UoM           | INTEGER  |        | no    | -     | yes  | Reference to [UoM](UoM)                                     |
| Price         | DOUBLE   |        | no    | -     | -    |                                                             |
| Net           | DOUBLE   |        | -     | yes   | -    | Quantity * Price                                            |
| VAT           | DOUBLE   |        | -     | -     | -    |                                                             |
| Gross         | DOUBLE   |        | -     | yes   | -    | Net + VAT                                                   |

### SalesInvoicePaymentEntry

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| SalesInvoice  | INTEGER  |        | no    | -     | yes  | Reference to [Sales Invoice](Sales-Invoices#salesinvoice)   |
| PaymentEntry  | INTEGER  |        | no    | -     | yes  | Reference to [Payment Entry](Payment-Entries#paymententry)  |
| Amount        | DOUBLE   |        | -     | -     | -    | Amount from the payment assigned to this invoice            |



