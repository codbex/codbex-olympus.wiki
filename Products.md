Product can be an item or service that could be sold or purchased.

### Product

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the product                            |
| Company       | INTEGER  |        | no    | -     | yes  | Which company is the product related to        |
| Category      | INTEGER  |        | no    | -     | yes  | Which category is the product in               |
| VAT           | INTEGER  | 20     | no    | -     | yes  | Which tax rate is applicable                   |
| Price         | DOUBLE   | 4      | no    | -     | -    |                                                |
| Total         | DOUBLE   |        | -     | yes   | -    | Price + VAT                                    |
