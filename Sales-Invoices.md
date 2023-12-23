Sales Invoices
---

A sales invoice commercial document issued by a seller to a buyer relating to a sale transaction and indicating the products, quantities, and agreed-upon prices for products or services the seller had provided the buyer.

https://en.wikipedia.org/wiki/Invoice

### Sales Invoice

#### Entity Definition

* Entity Type: `PRIMARY`

| Field         | Type     | Length | Calc? | Ref? | Description                                   |
| ------------- | -------- | ------ | ----- | ---- | --------------------------------------------- |
| Id            | INTEGER  |        | -     | -    |                                               |
| Number        | VARCHAR  | 20     | -     | -    |                                               |
| Date          | DATE     |        | -     | -    |                                               |
| Due           | DATE     |        | -     | -    |                                               |
| Customer      | INTEGER  |        | -     | yes  | Reference to [Customer](customers)            |
| Amount        | DOUBLE   |        | yes   | -    | Updated on SalesInvoiceItem new/update/delete |
| Currency      | INTEGER  |        | -     | yes  | Reference to [Currency](currencies)           |
| VAT           | DOUBLE   |        | yes   | -    | Updated on SalesInvoiceItem new/update/delete |
| Discount      | DOUBLE   |        | -     | -    | % Discount                                    |
| Taxes         | DOUBLE   |        | -     | -    | % Taxes (other than VAT)                      |
| Total         | DOUBLE   |        | yes   | -    | Updated on SalesInvoiceItem new/update/delete |
| Conditions    | VARCHAR  | 200    | -     | -    | Conditions about payment                      |
| PaymentMethod | INTEGER  |        | -     | yes  | Reference to [PaymentMethod](payment-methods) |
| SentMethod    | INTEGER  |        | -     | yes  | Reference to [SentMethod](sent-methods)       |
| Name          | VARCHAR  | 200    | yes   | -    | Number/Date/Amount/Customer.Name              |

#### Custom Actions

* Print

### Sales Invoice Item

#### Entity Definition

* Entity Type: `DEPENDENT`

| Field         | Type     | Length | Calc? | Ref? | Description                                   |
| ------------- | -------- | ------ | ----- | ---- | --------------------------------------------- |
| Id            | INTEGER  |        | -     | -    |                                               |
| SalesInvoice  | INTEGER  |        | -     | yes  | Reference to [Sales Invoice](sales-invoices)  |
| Name          | VARCHAR  | 2000   | -     | -    | Free text representing Product/Service        |
| Quantity      | DOUBLE   |        | -     | -    |                                               |
| Price         | DOUBLE   |        | -     | -    |                                               |
| Amount        | DOUBLE   |        | -     | -    |                                               |


