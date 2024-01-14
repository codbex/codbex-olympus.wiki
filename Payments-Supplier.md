Payment to Supplier is a useful way to create [Payments](Payments). After creation, update or deletion of this document, all the necessary information is transferred to the target [Payment](Payments#payment) document with proper internal linking.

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