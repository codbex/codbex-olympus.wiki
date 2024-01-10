Sale Order confirms the sale of goods or services, once it is done, an invoice can be created.

### Sale Order

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Number        | VARCHAR  | 10     | no    | -     | -    |                                                |
| Date          | DATE     |        | no    | -     | -    |                                                |
| Due           | DATE     |        | -     | -     | -    |                                                |
| Customer      | INTEGER  |        | no    | -     | yes  | Reference to [Customer](Customers)             |
| Amount        | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.Amount)                   |
| Currency      | INTEGER  |        | -     | -     | yes  | Reference to [Currency](Currencies)            |
| VAT           | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.VAT)                      |
| Discount      | DOUBLE   |        | -     | -     | -    | % Discount                                     |
| Taxes         | DOUBLE   |        | -     | -     | -    | % Taxes (other than VAT)                       |
| Total         | DOUBLE   |        | -     | yes   | -    | Amount - %Discount + VAT + %Taxes              |
| Conditions    | VARCHAR  | 200    | -     | -     | -    | Conditions about payment                       |
| PaymentMethod | INTEGER  |        | -     | -     | yes  | Reference to [Payment Method](Payment-Methods) |
| SentMethod    | INTEGER  |        | -     | -     | yes  | Reference to [Sent Method](Sent-Methods)       |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Customer.Name/Number/Date/Amount               |
| UUID          | VARCHAR  | 36     | no    | -     | -    |                                                |

#### Custom Actions

* Generate Invoice


### Sales Order Item

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Sales Order   | INTEGER  |        | no    | -     | yes  | Reference to [Sales Order](Sales-Orders#sales-order)        |
| Name          | VARCHAR  | 2000   | no    | -     | -    | Free text representing Product/Service                      |
| Quantity      | DOUBLE   |        | no    | -     | -    |                                                             |
| UoM           | INTEGER  |        | no    | -     | -    | Reference to [UoM](UoM#UoM)                                 |
| Price         | DOUBLE   |        | no    | -     | -    |                                                             |
| Amount        | DOUBLE   |        | -     | yes   | -    | Quantity * Price                                            |


