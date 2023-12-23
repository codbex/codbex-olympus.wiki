Sales Invoices
---

A sales invoice commercial document issued by a seller to a buyer relating to a sale transaction and indicating the products, quantities, and agreed-upon prices for products or services the seller had provided the buyer.

https://en.wikipedia.org/wiki/Invoice

### Sales Invoice

#### Entity Definition

| Field         | Type     | Length | Calc? | Ref? | Description                                   |
| ------------- | -------- | ------ | ----- | ---- | --------------------------------------------- |
| Id            | INTEGER  |        | -     | -    |                                               |
| Number        | VARCHAR  | 20     | -     | -    |                                               |
| Date          | DATE     |        | -     | -    |                                               |
| Due           | DATE     |        | -     | -    |                                               |
| Customer      | INTEGER  |        | -     | yes  | Reference to [Customer](customer)             |
| Amount        | DOUBLE   |        | yes   | -    | Updated on SalesInvoiceItem new/update/delete |
| Currency      | INTEGER  |        | -     | yes  | Reference to [Currency](currency)             |
| VAT           | DOUBLE   |        | yes   | -    | Updated on SalesInvoiceItem new/update/delete |
| Discount      | DOUBLE   |        | -     | -    | % Discount                                    |
| Taxes         | DOUBLE   |        | -     | -    | % Taxes (other than VAT)                      |
| Total         | DOUBLE   |        | yes   | -    | Updated on SalesInvoiceItem new/update/delete |
| Conditions    | VARCHAR  | 200    | -     | -    | Conditions about payment                      |
| PaymentMethod | INTEGER  |        | -     | yes  | Reference to [PaymentMethod](payment-method)  |
| SentMethod    | INTEGER  |        | -     | yes  | Reference to [SentMethod](sent-method)        |
| Name          | VARCHAR  | 200    | yes   | -    | Number/Date/Amount/Customer.Name              |

#### Custom Actions

* Print


