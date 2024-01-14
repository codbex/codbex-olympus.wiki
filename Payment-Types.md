Payment Types brings more information about the payments itself and how to be processed further.

### Payment Type

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the payment type                       |
| Debit         | INTEGER  |        | -     | -     | -    | Account for Debit                              |
| Credit        | INTEGER  |        | -     | -     | -    | Account for Credit                             |

#### Predefined Data

| Id | Name                     | Debit | Credit |
| -- | ------------------------ | ----- | ------ |
| 1  | Customer Invoice         |       |        |
| 2  | Customer Order (Advance) |       |        |
| 3  | Customer Debit Note      |       |        |
| 4  | Customer Credit Note     |       |        |
| 5  | Supplier Invoice         |       |        |
| 6  | Supplier Order (Advance) |       |        |
| 7  | Supplier Debit Note      |       |        |
| 8  | Supplier Credit Note     |       |        |
| 9  | Employee Salary          |       |        |
| 10 | Employee Bonus           |       |        |
| 11 | Employee Expense Claim   |       |        |
| 12 | Taxes VAT                |       |        |
| 13 | Taxes Income             |       |        |
| 14 | Taxes Other              |       |        |
| 15 | Shareholder Investment   |       |        |
| 16 | Shareholder Dividend     |       |        |
| 17 | Student Scholarship      |       |        |



