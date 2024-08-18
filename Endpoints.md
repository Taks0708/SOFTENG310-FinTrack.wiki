Please note that as it stands the backend runs on localhost port 4000. So for now, all endpoints must start with http://localhost:4000

If the endpoint has `REQUIRES VERIFICATION` above it, it means that a valid token must be passed along with any requests to this endpoint. This essentially means that you must ensure users are logged in first before making these requests. 

Once a user is logged in, the token should automatically be passed in with any requests made. This can be see in `src/frontend/App.js`.

## User Endpoints 
If you want to add more user endpoints, follow the convention of: `/user/{the desired endpoint}`.

These new endpoints should be registered in `src/backend/routes/users.js`. The actual function associated with said endpoint should be placed in `src/backend/controllers/usersController.js`

<br />

`http://localhost:4000/user/login`

Accepted requests:
* **POST**: Logs the user in and returns verification token in the response , this token is used to identify the user. 
    * Request body should be a JSON object with the fields: `email, password`

**NOTE**: The token will expire after a day, so a user must log in again after a day passes to acquire a new one.

 
<br />

`http://localhost:4000/user/signup`

Accepted requests:
* **POST**: Creates a new account with the email and password sent and returns a verification token in the response. If the account already exists, an unsuccessful response is returned instead.
    * Request body should be a JSON object with the fields: `email, password`

**NOTE**: The token will expire after a day, so a user must log in again after a day passes to acquire a new one.

<br />

`http://localhost:4000/user/balance`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets the user's current balance (sum of all income and expenses) in NZD
    * No request body needed
* **PATCH**: Sets the user's current balance in NZD. This should override the process of adding together all income and expenses, so it could be used to "reset" a users balance.
    * Request body should be a JSON object with the field: `balance`

<br />

`http://localhost:4000/user/goal`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets the user's current savings goal in NZD
    * No request body needed
* **PATCH**: Sets the user's current savings goal in NZD. 
    * Request body should be a JSON object with the field: `goal`


## Transaction Endpoints
If you want to add more transaction endpoints, follow the convention of: `/transaction/{the desired endpoint}`.

These new endpoints should be registered in `src/backend/routes/transactions.js`. The actual function associated with said endpoint should be placed in `src/backend/controllers/transactionsController.js`

<br />


`http://localhost:4000/transaction`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets all transactions 
    * Request body should be a JSON object with the field: `amount, title, description`
* **POST**: Creates a transaction (positive amount for income and negative amount for expense). Since the user token is passed alongside this request, this new transaction will be associated with said user. This also automatically updates the user's balance.
    * Request body should be a JSON object with the field: `amount, title, description`




REQUIRES VERIFICATION

Get requests : 

endpoint - http://localhost:4000/transaction/page/:pagenumber

Params : pagenumber = x 
you must put the pagenumber you want into the actual endpoint so /pagenumber at the end just concatonate the pagenumber variable onto your request

- for this you just need to in the request params assign a value pagenumber , this will return the users transactions. It bassicly just works in the way you would expect
  if you do the pagenumber =1 you get the first ten transactions // frontend peeps please let me know if you want to change the number of requests 
   
delete

ENdpoint - http://localhost:4000/transaction/:transactionID

