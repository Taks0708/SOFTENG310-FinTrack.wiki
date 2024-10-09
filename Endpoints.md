Please note that as it stands the backend runs on localhost port 4000. So for now, all endpoints must start with `http://localhost:4000`

If the endpoint has `REQUIRES VERIFICATION` above it, it means that a valid token must be passed along with any requests to this endpoint. This essentially means that you must ensure users are logged in first before making these requests. 

Once a user is logged in, the token should automatically be passed in with any requests made. This can be see in `src/frontend/App.js`.

To create new endpoints, please place all database interaction code (e.g. interacting with the database via SQL) in `backend/src/services`, create functions that will be called by the endpoint in `backend/src/controllers` and register the function with an endpoint at `backend/src/routes`

## User Endpoints 
If you want to add more user endpoints, follow the convention of: `/user/{the desired endpoint}`.

These new endpoints should be registered in `backend/src/routes/users.js`. The actual function associated with said endpoint should be placed in `backend/src/controllers/usersController.js`

<br />

### `http://localhost:4000/user/login`

Accepted requests:
* **POST**: Logs the user in and returns verification token in the response , this token is used to identify the user. 
    * Request body should be a JSON object with the fields: `email, password`
    * Returns a `result` object with the field: `token`

**NOTE**: The token will expire after a day, so a user must log in again after a day passes to acquire a new one.

 
<br />

### `http://localhost:4000/user/signup`

Accepted requests:
* **POST**: Creates a new account with the email and password sent and returns a verification token in the response. If the account already exists, an unsuccessful response is returned instead.
    * Request body should be a JSON object with the fields: `email, password`
    * Returns a `result` object with the field: `token`

**NOTE**: The token will expire after a day, so a user must log in again after a day passes to acquire a new one.

<br />

### `http://localhost:4000/user/balance`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets the user's current balance (sum of all income and expenses) in NZD
    * No request body needed
    * Returns a `result` object with the field: `balance`
* **PATCH**: Sets the user's current balance in NZD. This should override the process of adding together all income and expenses, so it could be used to "reset" a users balance.
    * Request body should be a JSON object with the field: `balance`
    * Returns an object with no relevant fields

<br />

### `http://localhost:4000/user/goal`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets the user's current savings goal in NZD
    * No request body needed
    * Returns a `result` object with the field: `saving_goal`
* **PATCH**: Sets the user's current savings goal in NZD. 
    * Request body should be a JSON object with the field: `goal`
    * Returns an object with no relevant fields


## Transaction Endpoints
If you want to add more transaction endpoints, follow the convention of: `/transaction/{the desired endpoint}`.

These new endpoints should be registered in `src/backend/routes/transactions.js`. The actual function associated with said endpoint should be placed in `backend/src/controllers/transactionsController.js`

<br />


### `http://localhost:4000/transaction`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets all transactions 
    * No request body needed
    * Returns a `result` object which is an array of fields: `id, amount, title, description, created_at`
* **POST**: Creates a transaction (positive amount for income and negative amount for expense). Since the user token is passed alongside this request, this new transaction will be associated with said user. This also automatically updates the user's balance.
    * Request body should be a JSON object with the fields: `amount, title, description`
    * Returns an object with no relevant fields

<br />


### `http://localhost:4000/transaction/page/:pagenumber`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **pagenumber**: The page of transactions you want

Accepted requests:
* **GET**: Gets the (**pagenumber** * 10)th to (**pagenumber** * 10) + 10th transactions, from newest to oldest transaction. In other words, it fetches transaction in chunks of 10. The amount of transactions to get at a time can be changed in `backend/src/services/transactionService.js`
    * No request body needed
    * Returns a `result` object which is an array of fields: `id, amount, title, description, created_at`

<br />

### `http://localhost:4000/transaction/:transactionID`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **transactionID**: The ID of the transaction you want to delete. Remember that you can get a transaction's ID from the array returned by certain endpoints after a GET request.

Accepted requests:
* **DELETE**: Deletes the transaction associated with the user that has the transaction ID specified. This will update the balance accordingly
    * No request body needed.
    * Returns an object with no relevant fields.

### `http://localhost:4000/transaction/:transactionID`

Path Parameters: 
* **transactionID**: The ID of the transaction you want to edit. Remember that you can get a transaction's ID from the array returned by certain endpoints after a GET request.

Accepted requests:
* **PUT**: edits the transaction associated with the user that has the transaction ID specified. This will update the balance accordingly
    * Request body should be a JSON object with the fields: `amount, title, description`
    * Returns an object with no relevant fields.

### `http://localhost:4000/transaction/metrics`

Path Parameters: 
* N/A

Accepted requests:
* **GET**: Returns two JSON objects:
    *  `monthlyMetrics`, which includes the monthly spending, monthly income, percentage spent, and percentage saved
    *  `lifetimeMetrics`, which includes the total spending and total income

## Gemini Endpoints 
If you want to add more Gemini API endpoints, follow the convention of: `/api/{the desired endpoint}`.
If you want to add another API endpoint, recommend the convention of: `/other_api_name/{the desired endpoint}`.

These new endpoints should be registered in `backend/src/routes/luckyAdviser.js`. The actual function associated with said endpoint should be placed in `backend/src/controllers/luckyAdviserController.js`.

<br />

### `http://localhost:4000/api/generate-response`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **POST**: Generates a response based on the provided prompt.
    * Request body should be a JSON object with the field: `prompt`
    * Returns a `result` object with the generated response.

<br />

### `http://localhost:4000/api/lucky-advice`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **POST**: Retrieves a lucky piece of advice.
    * No request body needed
    * Returns a `result` object with the advice.

### Notes
- Ensure that requests to these endpoints include a valid token for verification.
- Implement error handling in your controller functions to manage any issues that arise during request processing.
