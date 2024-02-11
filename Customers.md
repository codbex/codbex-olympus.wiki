Customer is a person who buys goods or a services

### Customer

**Entity Definition**

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`
* Module: https://github.com/codbex/codbex-partners

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the company or the individual          |
| Contact       | VARCHAR  | 200    | -     | -     | -    | Name of the contact person                     |
| Email         | VARCHAR  | 100    | -     | -     | -    |                                                |
| Phone         | VARCHAR  | 20     | -     | -     | -    |                                                |
| Address       | VARCHAR  | 200    | -     | -     | -    |                                                |
| PostCode      | VARCHAR  | 20     | -     | -     | -    |                                                |
| City          | INTEGER  |        | -     | -     | yes  | Reference to [Cities](Cities)                  |
| Country       | INTEGER  |        | -     | -     | yes  | Reference to [Countries](Countries)            |
| TIN           | VARCHAR  | 20     | -     | -     | -    | Tax identification number                      |
| IBAN          | VARCHAR  | 34     | -     | -     | -    | Bank account number                            |

### CustomerNote

**Entity Definition**

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`
* Module: https://github.com/codbex/codbex-partners

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Customer      | INTEGER  |        | no    | -     | yes  | Reference to [Customer](Customers#customer)                 |
| Note          | VARCHAR  | 5000   | no    | -     | -    | Free text                                                   |


