Category is a characteristic of the product that puts it in a group based on similarities

### Category

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the category                           |
| CompanyId     | INTEGER  |        | -     | -     | yes  | Reference to the company which uses that group |