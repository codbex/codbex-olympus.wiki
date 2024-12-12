Lead is a contact that could become potential customer

### Lead

#### Entity Definition

* Entity Type: `Primary Entity`
* Layout Type: `Manage Entities`
* Module: https://github.com/codbex/codbex-opportunities

| Field         | Type     | Length | Null? | Calc? | Ref? | Description                                    |
| ------------- | -------- | ------ | ----- | ----- | ---- | ---------------------------------------------- |
| Id            | INTEGER  |        | no    | -     | -    |                                                |
| Name          | VARCHAR  | 200    | no    | -     | -    | Name of the company or the individual          |
| Contact       | VARCHAR  | 200    | -     | -     | -    | Name of the contact person                     |
| Email         | VARCHAR  | 100    | -     | -     | -    |                                                |
| Phone         | VARCHAR  | 20     | -     | -     | -    |                                                |


#### Custom Actions

* Make Opportunity from this Lead

