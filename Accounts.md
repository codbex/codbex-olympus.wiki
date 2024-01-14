Chart of Accounts (COA) of the Company.

### Account

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the account                            |
| Code          | INTEGER  |        | no    | -     | -    | Code of the account                            |
| Active        | BOOLEAN  |        | no    | -     | -    | Whether the account is selectable              |

#### Predefined Data

| Id | Name                 | Code     | Active? | Normal |
| ------------------------- | -------- | ------- |--------|
| 1  | Assets               | 1000     | yes     | 1      |
| 1  | Bank                 | 1001     | yes     | 1      |
| 1  | Cash                 | 1010     | yes     | 1      |
| 2  | Accounts receivable  | 1100     | yes     | 1      |
| 3  | Inventory            | 1200     | yes     | 1      |
| 4  | Liabilities          | 2000     | yes     | -1     |
| 5  | Accounts payable     | 2100     | yes     | -1     |
| 5  | Sales tax control    | 2200     | yes     | -1     |
| 5  | Purchase tax control | 2201     | yes     | -1     |
| 5  | VAT liability        | 2202     | yes     | -1     |
| 6  | Equity               | 3000     | yes     | -1     |
| 6  | Capital              | 3100     | yes     | -1     |
| 6  | Retained earnings    | 3200     | yes     | -1     |
| 6  | Income               | 4000     | yes     | -1     |
| 6  | Sales                | 4010     | yes     | -1     |
| 6  | Shipping             | 4030     | yes     | -1     |
| 6  | Expenses             | 5000     | yes     | 1      |
| 6  | Cost of goods sold   | 5100     | yes     | 1      |
| 6  | Direct expenses      | 5200     | yes     | 1      |
| 6  | Overheads            | 5300     | yes     | 1      |



