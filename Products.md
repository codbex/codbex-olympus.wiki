Product can be an item or service that could be sold or purchased.

### Product

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the product                            |
| Model         | VARCHAR  | 200    | no    | -     | -    | Model of the product                            |
| Company       | INTEGER  |        | no    | -     | yes  | Which company is the product related to        |
| Category      | INTEGER  |        | no    | -     | yes  | Which category is the product in [Product Category](Product-Categories#productcategory)               |
| SKU           | VARCHAR  | 64     | -     | -     | -    |                                                |
| UPC           | VARCHAR  | 20     | -     | -     | -    |                                                |
| EAN           | VARCHAR  | 20     | -     | -     | -    |                                                |
| Jan           | VARCHAR  | 20     | -     | -     | -    |                                                |
| ISBN          | VARCHAR  | 20     | -     | -     | -    |                                                |
| MPN           | VARCHAR  | 20     | -     | -     | -    |                                                |
| Manufacturer  | INTEGER  |        | -     | -     | -    | Reference to the [Manufacturer](Manufacturers#manufacturer)|
| Location      | VARCHAR  | 20     | -     | -     | -    |                                                |
| Quantity      | INTEGER  |        | -     | -     | -    |                                                |
| UoM           | INTEGER  |        | -     | -     | -    | Reference to the [UoM](UoM#UoM)                |
| Image         | VARCHAR  | 225    | -     | -     | -    |                                                |
| Shipping      | TINYINT  | 1      | -     | -     | -    |                                                |
| Price         | DECIMAL  | 4      | no    | -     | -    |                                                |
| Points        | INTEGER  | 8      | -     | -     | -    |                                                |
| DateAvailable | DATE     | 20     | -     | -     | -    |                                                |
| Weight        | DECIMAL  | 20     | no    | -     | -    |                                                |
| Length        | DECIMAL  | 20     | no    | -     | -    |                                                |
| Height        | DECIMAL  | 20     | no    | -     | -    |                                                |
| Subtract      | TINYINT  | 1      | no    | -     | -    |                                                |
| Minimum       | INTEGER  | 10     | no    | -     | -    |                                                |
| DateAdded     | TIMESTAMP| 20     | no    | -     | -    |                                                |
| DateModified  | TIMESTAMP| 20     | -     | -     | -    |                                                |
| StockStatus   | IINTEGER |        | no    | yes   | -    |                                                |
