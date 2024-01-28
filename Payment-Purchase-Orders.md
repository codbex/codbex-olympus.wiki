Payment by Purchase Order is a document to prove that an amount of money is paid by a given Purchase Order.

Once Purchase Invoice is issued then only the link to the corresponding payment entry is established via [Purchase Invoice Payment Entry](Purchase-Invoices#purchaseinvoicepaymententry).

### PaymentPurchaseOrder

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Master Entities`

| Field            | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ---------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id               | INTEGER  |        | no    | -     | -    |                                                |
| PurchaseOrder    | INTEGER  |        | no    | -     | yes  | Reference to [Purchase Order](Purchase-Orders#purchaseorder)   |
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
| Direction        | INTEGER  |        | no    | -     | yes  | Reference to [Payment Direction](Payment-Directions) |
| Status           | INTEGER  |        | no    | -     | yes  | Reference to [Payment Status](Payment-Statuses) |
| Type             | INTEGER  |        | no    | -     | yes  | Reference to [Payment Type](Payment-Types)     |
| UUID             | VARCHAR  | 36     | -     | yes   | -    | Random UUID generated                          |
| Reference        | VARCHAR  | 36     | no    | -     | -    | Reference via UUID of the source document      |

#### Actions

* Print
* Reconcile

#### Triggers

* PaymentEntry is to be created
