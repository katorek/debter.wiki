# Welcome to the debter wiki!

## REST Endpoints
* `GET /debts` - lists all debts in DB
* `GET /debts/{USER}` - lists all debts asociated with given USER
* `POST /bill` - parses JSON bill, converts it to the list of debts and saves to database
 ### `Bill` structure
* `products`: list of `Product`
* `debtors`: list of String
* `creditor`: String

### `Product` structure
* `name`: String
* `price`: Double
* `debtor`: String
* `creditor`: String
* `everyonePays`: Boolean