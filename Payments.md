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
| AccountIBAN      | VARCHAR  | 22     | no    | -     | -    | Company's registered IBAN                      |
| CounterpartyIBAN | VARCHAR  | 22     | no    | -     | -    | IBAN of the counterparty                       |
| CounterpartyName | VARCHAR  | 22     | no    | -     | -    | Name of the counterparty                       |
| Amount           | DOUBLE   |        | no    | -     | -    |                                                |
| Currency         | INTEGER  |        | no    | -     | yes  | Reference to [Currency](Currencies)            |
| Reason           | VARCHAR  | 100    | -     | -     | -    |                                                |
| Description      | VARCHAR  | 100    | -     | -     | -    |                                                |
| Company          | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Direction        | INTEGER  |        | no    | -     | -    | 1 for incoming and -1 for outgoing             |
| Type             | INTEGER  |        | no    | -     | -    | Reference to [Payment Type](Payment-Types)     |
| UUID             | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference        | INTEGER  |        | no    | -     | -    | Reference via UUID of the source document      |

#### Custom Actions

* Print
* Reconcile

### Payment Customer

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ---------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                |
| Customer         | INTEGER  |        | no    | -     | yes  | Reference to [Customer](Customers)             |
| Date             | DATE     |        | no    | -     | -    |                                                |
| Valor            | DATE     |        | no    | -     | -    |                                                |
| AccountIBAN      | VARCHAR  | 22     | no    | -     | -    | Company's registered IBAN                      |
| CounterpartyIBAN | VARCHAR  | 22     | no    | -     | -    | IBAN of the counterparty                       |
| CounterpartyName | VARCHAR  | 22     | no    | -     | -    | Name of the counterparty                       |
| Amount           | DOUBLE   |        | no    | -     | -    |                                                |
| Currency         | INTEGER  |        | no    | -     | yes  | Reference to [Currency](Currencies)            |
| Reason           | VARCHAR  | 100    | -     | -     | -    |                                                |
| Description      | VARCHAR  | 100    | -     | -     | -    |                                                |
| Company          | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Type             | INTEGER  |        | no    | -     | -    | Reference to [Payment Customer Type](Payment-Customer-Types)     |
| UUID             | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |

### Payment Supplier

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ---------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                |
| Supplier         | INTEGER  |        | no    | -     | yes  | Reference to [Supplier](Suppliers)             |
| Date             | DATE     |        | no    | -     | -    |                                                |
| Valor            | DATE     |        | no    | -     | -    |                                                |
| AccountIBAN      | VARCHAR  | 22     | no    | -     | -    | Company's registered IBAN                      |
| CounterpartyIBAN | VARCHAR  | 22     | no    | -     | -    | IBAN of the counterparty                       |
| CounterpartyName | VARCHAR  | 22     | no    | -     | -    | Name of the counterparty                       |
| Amount           | DOUBLE   |        | no    | -     | -    |                                                |
| Currency         | INTEGER  |        | no    | -     | yes  | Reference to [Currency](Currencies)            |
| Reason           | VARCHAR  | 100    | -     | -     | -    |                                                |
| Description      | VARCHAR  | 100    | -     | -     | -    |                                                |
| Company          | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Type             | INTEGER  |        | no    | -     | -    | Reference to [Payment Supplier Type](Payment-Supplier-Types)     |
| UUID             | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |

### Payment Employee

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ---------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                |
| Employee         | INTEGER  |        | no    | -     | yes  | Reference to [Employee](Employees)             |
| Date             | DATE     |        | no    | -     | -    |                                                |
| Valor            | DATE     |        | no    | -     | -    |                                                |
| AccountIBAN      | VARCHAR  | 22     | no    | -     | -    | Company's registered IBAN                      |
| CounterpartyIBAN | VARCHAR  | 22     | no    | -     | -    | IBAN of the counterparty                       |
| CounterpartyName | VARCHAR  | 22     | no    | -     | -    | Name of the counterparty                       |
| Amount           | DOUBLE   |        | no    | -     | -    |                                                |
| Currency         | INTEGER  |        | no    | -     | yes  | Reference to [Currency](Currencies)            |
| Reason           | VARCHAR  | 100    | -     | -     | -    |                                                |
| Description      | VARCHAR  | 100    | -     | -     | -    |                                                |
| Company          | INTEGER  |        | -     | -     | yes  | Reference to [Companies](Companies)            |
| Type             | INTEGER  |        | no    | -     | -    | Reference to [Payment Employee Type](Payment-Employee-Types)     |
| UUID             | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |

### Payment Sales Invoice

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Payment       | INTEGER  |        | no    | -     | yes  | Reference to [Payment](Payment#payment)                     |
| SalesInvoice  | INTEGER  |        | no    | -     | yes  | Reference to [Sales Invoices](Sales-Invoices)               |
| Amount        | DOUBLE   |        | no    | -     | -    | Amount assigned for this Sales Invoice                      |

### Payment Purchase Invoice

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field           | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| --------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id              | INTEGER  |        | no    | -     | -    |                                                             |
| Payment       | INTEGER  |        | no    | -     | yes  | Reference to [Payment](Payment#payment)                     |
| PurchaseInvoice | INTEGER  |        | no    | -     | yes  | Reference to [Purchase Invoices](Purchase-Invoices)         |
| Amount          | DOUBLE   |        | no    | -     | -    | Amount assigned for this Purchase Invoice                   |

### Payment Sales Order

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| Payment       | INTEGER  |        | no    | -     | yes  | Reference to [Payment](Payment#payment)                     |
| SalesOrder    | INTEGER  |        | no    | -     | yes  | Reference to [Sales Orders](Sales-Orders)                   |
| Amount        | DOUBLE   |        | no    | -     | -    | Amount assigned for this Sales Order                        |

### Payment Purchase Order

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field           | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| --------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id              | INTEGER  |        | no    | -     | -    |                                                             |
| Payment         | INTEGER  |        | no    | -     | yes  | Reference to [Payment](Payment#payment)                     |
| PurchaseOrder   | INTEGER  |        | no    | -     | yes  | Reference to [Purchase Orders](Purchase-Orders)             |
| Amount          | DOUBLE   |        | no    | -     | -    | Amount assigned for this Purchase Order                     |

