Payslip is the structure as well as the Net, Gross and Total amounts per Employee for a given period.

### Payslip

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | -     | yes   | -    | Employee.Name/StartDate/EndDate                |
| Company       | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Employee      | INTEGER  |        | no    | -     | yes  | Reference to [Employee](Employees)             |
| StartDate     | DATE     |        | no    | -     | -    |                                                |
| EndDate       | DATE     |        | no    | -     | -    |                                                |
| Currency      | INTEGER  |        | -     | -     | yes  | Reference to [Currency](Currencies)            |
| Net           | DOUBLE   |        | -     | yes   | -    |                                                |
| Gross         | DOUBLE   |        | -     | yes   | -    |                                                |
| Total         | DOUBLE   |        | -     | yes   | -    |                                                |

#### Custom Actions

* Print

### Payslip Item

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Payslip       | INTEGER  |        | no    | -     | yes  | Reference to [Payslip](Payslips#Payslip)                    |
| Name          | VARCHAR  | 2000   | no    | -     | -    | Free text representing Product/Service                      |
| Amount        | DOUBLE   |        | -     | yes   | -    | Quantity * Price                                            |
| Direction     | INTEGER  |        | no    | -     | yes  | Reference to [Salary Item Direction](Salary-Item-Direction) |

### Payslip Payment

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Payslip       | INTEGER  |        | no    | -     | yes  | Reference to [Payslip](Payslips#payslip)  |
| Payment       | INTEGER  |        | no    | -     | yes  | Reference to [Payment](Payments#payment)                    |
| Amount        | DOUBLE   |        | -     | -     | -    | Amount from the payment assigned to this invoice            |

