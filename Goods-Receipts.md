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
| Store         | INTEGER  |        | -     | -     | yes  | Reference to [Stores](Stores)                  |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Net           | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.Net)                      |
| Currency      | INTEGER  |        | -     | -     | yes  | Reference to [Currency](Currencies)            |
| Gross         | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.Gross)                    |
| VAT           | DOUBLE   |        | -     | yes   | -    | SUM(SalesInvoiceItem.VAT)                      |
| Total         | DOUBLE   |        | -     | yes   | -    | Gross + VAT                                    |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Customer.Name/Number/Date/Total                |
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
| GoodsReceipt  | INTEGER  |        | no    | -     | yes  | Reference to [Goods Receipt](Goods-Receipts#goodsreceipt)   |
| Product       | VARCHAR  | 2000   | no    | -     | -    | Reference to [Product](Prodcuts#product)                    |
| Quantity      | DOUBLE   |        | no    | -     | -    |                                                             |
| UoM           | INTEGER  |        | -     | -     | -    | Reference to the [UoM](UoM#UoM)                             |
| Price         | DOUBLE   |        | no    | -     | -    |                                                             |
| Net           | DOUBLE   |        | -     | yes   | -    | Quantity * Price                                            |
| VAT           | DOUBLE   |        | -     | -     | -    |                                                             |
| Gross         | DOUBLE   |        | -     | yes   | -    | Net + VAT                                                   |



