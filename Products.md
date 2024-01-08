Product can be item or service that could be sold or purchased.

### Product

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the product                            |
| CompanyId     | INTEGER  |        | no    | -     | yes  | Which company is the product related to        |
| CategoryId    | INTEGER  |        | no    | -     | yes  | Which category is the product in               |
| TaxId         | VARCHAR  | 20     | no    | -     | yes  | Which tax rate is applicable                   |
| Price         | DOUBLE   | 4      | no    | -     | -    |                                                |
| UnitId        | INTEGER  |        |-      | -     | -    | Refers to the unit of measure for quantity     |
| Quantity      | DOUBLE   |        |-      | -     | -    | How much/many of this product is in stock      |
