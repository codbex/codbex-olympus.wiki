A Goods Receipt Note (GRN) is a document used in the purchasing and inventory management process to confirm the receipt of goods from a supplier.

### GoodsReceipt

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Number        | VARCHAR  | 20     | no    | -     | -    |                                                |
| Date          | DATE     |        | no    | -     | -    |                                                |
| Status        | INTEGER  |        | -     | -     | yes  | Reference to [Invoice Status](Invoice-Status)  |
| Store         | INTEGER  |        | -     | -     | yes  | Reference to [Stores](Stores)                  |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Customer.Name/Number/Date/Amount               |
| UUID          | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference     | VARCHAR  | 36     | -     | -     | -    | Reference via UUID to the PurchaseOrder        |

#### Custom Actions

* Print

### GoodsReceiptItem

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| GoodsReceipt  | INTEGER  |        | no    | -     | yes  | Reference to [Goods Receipt](GoodsReceipt#goodsreceipt)     |
| Product       | VARCHAR  | 2000   | no    | -     | -    | Reference to [Product](Prodcuts#product)                    |
| Quantity      | DOUBLE   |        | no    | -     | -    |                                                             |
| UoM           | INTEGER  |        | -     | -     | -    | Reference to the [UoM](UoM#UoM)                             |
| Price         | DOUBLE   |        | no    | -     | -    |                                                             |
| VAT           | INTEGER  |        | -     | -     | yes  | Reference to [VAT](VAT#vat)                                 |
| Amount        | DOUBLE   |        | -     | yes   | -    | Quantity * Price                                            |


