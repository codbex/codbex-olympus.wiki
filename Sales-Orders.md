Sale Order confirms the sale of goods or services, once it is done, an invoice can be created.

### Sale Order

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Number        | VARCHAR  | 20     | no    | -     | -    |                                                |
| Date          | DATE     |        | no    | -     | -    |                                                |
| Due           | DATE     |        | -     | -     | -    |                                                |
| Customer      | INTEGER  |        | no    | -     | yes  | Reference to [Customer](Customers)             |
| Amount        | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.Amount)                   |
| Currency      | INTEGER  |        | -     | -     | yes  | Reference to [Currency](Currencies)            |
| VAT           | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.VAT)                      |
| Discount      | DOUBLE   |        | -     | -     | -    | % Discount                                     |
| Taxes         | DOUBLE   |        | -     | -     | -    | % Taxes (other than VAT)                       |
| Total         | DOUBLE   |        | -     | yes   | -    | Amount - %Discount - VAT - %Taxes              |
| Conditions    | VARCHAR  | 200    | -     | -     | -    | Conditions about payment                       |
| PaymentMethod | INTEGER  |        | -     | -     | yes  | Reference to [Payment Method](Payment-Methods) |
| SentMethod    | INTEGER  |        | -     | -     | yes  | Reference to [Sent Method](Sent-Methods)       |
| Status        | INTEGER  |        | -     | -     | yes  | Reference to [Invoice Status](Invoice-Status)  |
| Document      | VARCHAR  | 200    | -     | -     | -    | Link to the scanned copy of the document       |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Customer.Name/Number/Date/Amount               |
| UUID          | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| RefUUID       | VARCHAR  | 36     | -     | -     | -    | Reference via UUID to the SalesOrder/WorkOrder |
