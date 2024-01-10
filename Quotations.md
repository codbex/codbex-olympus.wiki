Quotation is an exact request for products/services.

### Quotation

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the company or the individual          |
| Date          | DATE     |        | -     | -     | -    | Name of the contact person                     |
| Customer      | INTEGER  |        | -     | -     | yes  | Reference to [Customer](Customers#customers)   |


#### Quotation Item

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Quotation     | INTEGER  |        | no    | -     | yes  | Reference to [Quotation](Quotation#quotation)  |
| Quantity      | DOUBLE   |        | -     | -     | -    |                                                |
| UoM           | INTEGER  |        | -     | -     |      | Reference to [UoM](UoM#UoM)                    |
