Sales Order confirms the sale of goods or services, once it is done, an invoice can be created.

### SalesOrder

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`
* Module: https://github.com/codbex/codbex-orders

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Number        | VARCHAR  | 10     | no    | -     | -    |                                                |
| Date          | DATE     |        | no    | -     | -    |                                                |
| Due           | DATE     |        | -     | -     | -    |                                                |
| Customer      | INTEGER  |        | no    | -     | yes  | Reference to [Customer](Customers)             |
| Net           | DECMIAL  |        | -     | yes   | -    | SUM(SalesInvoiceItem.Net)                      |
| Currency      | INTEGER  |        | -     | -     | yes  | Reference to [Currency](Currencies)            |
| Gross         | DECMIAL  |        | -     | yes   | -    | SUM(SalesInvoiceItem.Gross)                    |
| Discount      | DECMIAL  |        | -     | -     | -    | % Discount                                     |
| Taxes         | DECMIAL  |        | -     | -     | -    | % Taxes (other than VAT)                       |
| VAT           | DECMIAL  |        | -     | yes   | -    | SUM(SalesInvoiceItem.VAT) - %Discount          |
| Total         | DECMIAL  |        | -     | yes   | -    | Gross - (Gross * Discount / 100) + (Gross * Taxes / 100) + VAT     |
| Conditions    | VARCHAR  | 200    | -     | -     | -    | Conditions about payment                       |
| PaymentMethod | INTEGER  |        | -     | -     | yes  | Reference to [Methods](Methods)                |
| SentMethod    | INTEGER  |        | -     | -     | yes  | Reference to [Methods](Methods)                |
| Status        | INTEGER  |        | -     | -     | yes  | Reference to [Invoice Status](Invoice-Status)  |
| Operator      | INTEGER  |        | -     | -     | yes  | Reference to [Employees](Employees)            |
| Document      | VARCHAR  | 200    | -     | -     | -    | Link to the scanned copy of the document       |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Customer.Name/Number/Date/Total                |
| UUID          | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference     | VARCHAR  | 36     | -     | -     | -    | Reference via UUID to the SalesOrder/WorkOrder |

#### Custom Actions

* Generate Invoice


### SalesOrderItem

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`
* Module: https://github.com/codbex/codbex-orders

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Sales Order   | INTEGER  |        | no    | -     | yes  | Reference to [Sales Order](Sales-Orders#salesorder)         |
| Name          | VARCHAR  | 2000   | no    | -     | -    | Free text representing Product/Service                      |
| Quantity      | DOUBLE   |        | no    | -     | -    |                                                             |
| UoM           | INTEGER  |        | no    | -     | yes  | Reference to [UoM](UoM)                                     |
| Price         | DECMIAL  |        | no    | -     | -    |                                                             |
| Net           | DECMIAL  |        | -     | yes   | -    | Quantity * Price                                            |
| VAT           | DECMIAL  |        | -     | -     | -    | Net * 0.2(depends of the country, for now 20% VAT           |
| Gross         | DECMIAL  |        | -     | yes   | -    | Net + VAT                                                   |


