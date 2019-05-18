
# API
All of the response include a `type` and `msg` object so you can display a [toast notification](https://fkhadra.github.io/react-toastify/) to the user.

***


### Delete user
###### Delete an existing user in the DB
**URL:** `/api/v0/delete`

**METHOD:** `POST`

**RESPONSE:** `{type, msg}`


***

### Create user
###### Create a new user in the DB
**URL:** `/api/v0/create-new`

**METHOD:** `POST`

**RESPONSE:** `{type, msg}`


***

### Login user
###### Get the nonce provided randomly by the back-end
**URL:** `/api/v0/auth/sign`

**METHOD:** `POST`

**REQUEST BODY:** `{ publicKey: <USER_PUBLIC_KEY>}`

**RESPONSE:** `{type, msg, nonce}`

***

### Verify signature
###### Authenticate the user based on the signature verification
**URL:** `/api/v0/auth/sign`

**METHOD:** `POST`

**REQUEST BODY:** `{ publicKey: <USER_PUBLIC_KEY>, signature: <USER_SIGNATURE>}`

**RESPONSE:** `{type, msg, nonce}`

### Logout
###### Logout users
**URL:** `/api/v0/auth/logout`

**METHOD:** `POST`

**RESPONSE:** `{type, msg}`
