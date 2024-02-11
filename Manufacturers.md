Manufacturer produces products that supplier sells.

### Manufacturer

**Entity Definition**

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`
* Module: https://github.com/codbex/codbex-partners

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the manufacturer                       |

### ManufacturerNote

**Entity Definition**

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`
* Module: https://github.com/codbex/codbex-partners

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Manufacturer  | INTEGER  |        | no    | -     | yes  | Reference to [Manufacturer](Manufacturers#manufacturer)     |
| Note          | VARCHAR  | 5000   | no    | -     | -    | Free text                                                   |