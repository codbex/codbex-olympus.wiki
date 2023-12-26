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

#### Custom Actions

* Print

### Payment Inbound

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| SalesInvoice  | INTEGER  |        | no    | -     | yes  | Reference to [Sales Invoices](Sales-Invoices)                 |
| Amount        | DOUBLE   |        | no    | -     | -    | Amount assigned for this Sales Invoice                      |

### Payment Outbound

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field           | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| --------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id              | INTEGER  |        | no    | -     | -    |                                                             |
| PurchaseInvoice | INTEGER  |        | no    | -     | yes  | Reference to [Purchase Invoices](Purchase-Invoices)         |
| Amount          | DOUBLE   |        | no    | -     | -    | Amount assigned for this Purchase Invoice                   |

### Advance Inbound

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| ------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                             |
| SalesOrder    | INTEGER  |        | no    | -     | yes  | Reference to [Sales Orders](Sales-Orders)                   |
| Amount        | DOUBLE   |        | no    | -     | -    | Amount assigned for this Sales Order                        |

### Advance Outbound

#### Entity Definition

* Entity Type: `Dependent Entity`
* Layout Type: `Manage Details Entities`

| Field           | Type     | Length | Null? | Calc? | Ref? | Description                                                 |
| --------------- | -------- | ------ | ----- | ----- | ---- | ----------------------------------------------------------- |
| Id              | INTEGER  |        | no    | -     | -    |                                                             |
| PurchaseOrder   | INTEGER  |        | no    | -     | yes  | Reference to [Purchase Orders](Purchase-Orders)             |
| Amount          | DOUBLE   |        | no    | -     | -    | Amount assigned for this Purchase Order                     |

