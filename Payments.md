Payment is a document to prove that an amount of money is paid.

### Payment

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ---------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                |
| Date             | DATE     |        | no    | -     | -    |                                                |
| Valor            | DATE     |        | no    | -     | -    |                                                |
| CompanyIBAN      | VARCHAR  | 22     | no    | -     | -    | Company's registered IBAN                      |
| CounterpartyIBAN | VARCHAR  | 22     | no    | -     | -    | IBAN of the counterparty                       |
| CounterpartyName | VARCHAR  | 100    | no    | -     | -    | Name of the counterparty                       |
| Amount           | DOUBLE   |        | no    | -     | -    |                                                |
| Currency         | INTEGER  |        | no    | -     | yes  | Reference to [Currency](Currencies)            |
| Reason           | VARCHAR  | 100    | -     | -     | -    |                                                |
| Description      | VARCHAR  | 100    | -     | -     | -    |                                                |
| Company          | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Direction        | INTEGER  |        | no    | -     | yes  | Reference to [Payment Direction](Payment-Direction) |
| Type             | INTEGER  |        | no    | -     | yes  | Reference to [Payment Type](Payment-Types)     |
| UUID             | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference        | VARCHAR  | 36     | no    | -     | -    | Reference via UUID of the source document      |
| Customer         | INTEGER  |        | no    | -     | yes  | Reference to [Customer](Customers)             |
| Supplier         | INTEGER  |        | no    | -     | yes  | Reference to [Supplier](Suppliers)             |
| Employee         | INTEGER  |        | no    | -     | yes  | Reference to [Employee](Employees)             |

#### Custom Actions

* Print
* Reconcile

### Payment Link

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Payment       | INTEGER  |        | no    | -     | yes  | Reference to [Payment](Payments#payment)                     |
| Reference     | VARCHAR  | 36     | no    | yes   | -    | Reference via UUID of the source document                   |
| Amount        | DOUBLE   |        | no    | -     | -    | Amount assigned for this Sales Invoice                      |
