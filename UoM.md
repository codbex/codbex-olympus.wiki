Unit of measure is the way the give quantity of a product.

### UoM

(Unit of Measures)

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`
* Module: https://github.com/codbex/codbex-uoms


| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    |                                                |
| Unit          | VARCHAR  | 20     | no    | -     | -    |                                                |
| Dimension     | INTEGER  |        | no    | -     | yes  | Reference to [Dimension](Dimensions)           |
| Numerator     | INTEGER  |        | no    | -     | -    |                                                |
| Denominator   | INTEGER  |        | no    | -     | -    |                                                |
| Rounding      | INTEGER  |        | no    | -     | -    |                                                |