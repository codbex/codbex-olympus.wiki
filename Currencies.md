This gives us opportunity to work with different currencies.

### Currency

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`
* Module: https://github.com/codbex/codbex-currencies

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the currency                           |
| Code          | VARCHAR  | 100    | -     | -     | -    | International code of the currency             |
| Rate          | DOUBLE   |        | -     | -     | -    | The exchange rate against the euro             |