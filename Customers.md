Customer is a person who buys goods or a service

https://dictionary.cambridge.org/dictionary/english/customer

### Customer

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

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
| IBAN          | VARCHAR  | 34     | -     | -     | -    | Bank account number                            |
| VAT           | VARCHAR  | 20     | -     | -     | -    | VAT identification number                      |




