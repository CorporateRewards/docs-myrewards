## Transactions

### Get all Transactions

This endpoint is designed to list all of a user’s transactions in json format.
The points transactions will be debits and credits with a description field.

All transactions listed in the response will be ordered so as to have the most
recent transaction last in the list.

Please remember that if a user transaction is performed on the MyRewards 2.0
platform since a request is made over the api – this balance will be out of date.

On the server side a check will be made that the user_id you are requesting is

- a valid user
- it is a user for the programme that your api key is scoped to.

That is to say that you can only retrieve transactions for users of your
MyRewards Programme.

The remote_transaction_id is documented in the POST endpoint for creating
transactions, this value is optional, therefore can be `null`

``` http
GET /api/v2/users/{user_id}/transactions HTTP/1.1
Authorization: Token token={APIKEY}:{SECRETKEY}
```

``` http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "id": 123,
    "user_id" : 123,
    "description" : "transactions",
    "value" : 100,
    "balance" : 100,
    "transaction_type" : "programme points",
    "remote_transaction_id": "your_id_here",
    "created_at" : "date_time"
  }
]
```

#### HTTP Request

`GET /api/v2/users/{user_id}/transactions`

#### Attributes

Parameters | Type | Info
---------- | ---- | ----
id | `integer` | id of this transaction
user_id | `integer` | user id of the user this transaction belongs
description | `string` | transaction description
value | `integer` | can be positive or negative. value of points on the transaction. Credit to the balance will be shown as a positive integer and debits will be negative
balance | `integer` | users running balance, at the time of the transaction
transaction_type | `string` | indicates the event which caused the transaction
remote_transaction_id | `integer` | optional - indicates a remote systems unique identifier for this transaction
created_at | `string` |

### Get last Transaction

This endpoint is designed to show the latest transaction for the given user in
json format. You can use this endpoint to find the user's current balance.

Please remember that if a user transaction is performed on the MyRewards 2.0
platform since a request is made over the api – this balance will be out of date.

On the server side a check will be made that the user\_id you are requesting is

- a valid user
- it is a user for the programme that your api key is scoped to.

That is to say that you can only retrieve the last transaction for users of your
MyRewards Programme.

The remote_transaction_id is documented in the POST endpoint for creating
transactions, this value is optional, therefore can be `null`

``` http
GET /api/v2/users/{user_id}/transactions/last HTTP/1.1
Authorization: Token token={APIKEY}:{SECRETKEY}
```

``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 123,
  "user_id" : 123,
  "description" : "transactions",
  "value" : 100,
  "balance" : 100,
  "transaction_type" : "programme points",
  "remote_transaction_id": "your_id_here",
  "created_at" : "date_time"
}
```

#### HTTP Request

`GET /api/v2/users/{user_id}/transactions/last`

#### Attributes

Parameters | Type | Info
---------- | ---- | ----
id | `integer` | id of this transaction
user_id | `integer` | user id of the user this transaction belongs
description | `string` | transaction description
value | `integer` | can be positive or negative. value of points on the transaction
balance | `integer` | users running balance, at the time of the transaction
transaction_type | `string` | indicates the event which caused the transaction
remote_transaction_id | `integer` | optional - indicates a remote systems unique identifier for this transaction  |   |
created_at | `string` | datetime indicating when this points transaction was created

### Create a Transaction

**Note this is 'v1' endpoint.** This endpoint is for either crediting or debiting points for a user.
This endpoint will respond with the MyRewards transaction id.
Points transactions have a type of either 'Credit' or 'Debit'.
A points transaction will also have a variety which will be one of:

Variety | Programme Points affecting? | Permitted Type
------- | --------------------------- | --------------
Programme points | Yes | Credit only
Points Error | Yes | Debit only
Person2Person transfer | Yes | Credit or debit (credit and debit must both be carried out for each user)
Adjustment | Yes | Credit or Debit
Account Closure | Programme config dependant | Debit only

Example below shows a transaction that will credit 100 points to a user debited from the programme balance. On the user's points statement a reason of 'Employee of the month' will be shown.

Optionally, set `send_notifications` to `true` to also send the programme's standard "Points awarded" email to the user. See the `send_notifications` parameter below for the rules.

``` http
POST /api/v1/users/{user_id}/transactions HTTP/1.1
Authorization: Token token={APIKEY}:{SECRETKEY}
Content-Type: application/json

{
  "send_notifications": true,
  "transaction":  {
    "transaction_type": "Credit",
    "variety": "Programme points",
    "points": 100,
    "reason": "Employee of the month",
    "remote_transaction_id": "YOUR_REMOTE_TRANSACTION_ID"
  }
}
```

``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 123
}
```
#### HTTP Request

`POST /api/v1/users/{user_id}/transactions`

#### Parameters

Parameters | Type | Info
---------- | ---- | ----
send_notifications | `boolean` | Optional - defaults to `false`. Sent at the top level of the request body, alongside `transaction`. When `true`, the programme's standard "Points awarded" email is sent to the user once the points have been credited. Uses the message configured in the programme's Reward messages. No email is sent when omitted or `false`, for debits, or when the transaction is rejected (for example invalid, zero points or the user is pending approval). A failure to send the email does not affect the transaction.
transaction_type | `string` | one of 'Credit' or 'Debit'
variety | `string` | Required - see above table and ensure validity with transaction_type
points | `integer` | Required - always greater than 0
reason | `string` | Required - free text up to 250 characters to describe transaction - appears on user points statement
remote_transaction_id | `string` | Optional - a value that can be used to identify this transaction by the client *Caution - there is no validation or constraints for data supplied under this key/field. This is left to the client system to enforce*

#### Error responses

Anything other than a 200 will mean that the transaction has failed to go through. It may or may not be appropriate to show only a generic message to indicate failure depending on the use case or level of automation. In either case it is recommended to log the error code and any body/message

Error Code | Meaning
---------- | -------
204 | No Content -- User not found
401 | Unauthorized -- Your API key is wrong.
402 | Forbidden -- User does not have enough points
406 | Not Acceptable -- Invalid Transaction
412 | Pre condition failed -- Programme does not have enough points and/or you have provided an invalid transaction type and variety combination.
500 | Internal Server Error -- We had a problem with our server. Try again later.


