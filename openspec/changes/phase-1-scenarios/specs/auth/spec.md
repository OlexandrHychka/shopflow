# Spec Delta

## MODIFIED Requirements

### Requirement: AUTH-001
WHEN a visitor sends a valid registration request, the API SHALL create an account and return a token.

#### Scenario: Valid registration
- **WHEN** a visitor sends a valid registration request
- **THEN** the API creates an account and returns a token

#### Scenario: Registration returns HTTP 201
- **WHEN** a visitor sends a valid registration request
- **THEN** the API returns HTTP 201 with `accessToken`, `tokenType`, `expiresIn` and `user` (Q-12)

#### Scenario: Password of exactly 8 characters
- **WHEN** a visitor registers with a password of exactly 8 characters
- **THEN** the API creates the account and returns HTTP 201

#### Scenario: Password of exactly 128 characters
- **WHEN** a visitor registers with a password of exactly 128 characters
- **THEN** the API creates the account and returns HTTP 201

#### Scenario: Email of exactly 254 characters
- **WHEN** a visitor registers with an email address of exactly 254 characters
- **THEN** the API creates the account and returns HTTP 201

#### Scenario: Email of 255 characters
- **WHEN** a visitor registers with an email address of 255 characters
- **THEN** the API returns HTTP 400 with `pointer: "/email"`, `code: too_long` and `source: body`

#### Scenario: Invalid registration creates no account
- **WHEN** a visitor sends a registration request with a password of 7 characters
- **THEN** the API returns HTTP 400 and no account exists for that email address

#### Scenario: Invalid registration does not block the address
- **WHEN** a registration with a password of 7 characters is rejected and the same visitor registers again with a valid password
- **THEN** the API returns HTTP 201, because the first request created no account

### Requirement: AUTH-002
IF the email address is already registered, THEN the API SHALL return HTTP 409.

#### Scenario: Duplicate email address
- **WHEN** a visitor sends a registration request with an email address that is already registered
- **THEN** the API returns HTTP 409

#### Scenario: Duplicate email address in a different case
- **WHEN** a visitor registers `user@example.com` and then sends a registration request with `User@Example.com`
- **THEN** the API returns HTTP 409, because the API lower-cases the address before the comparison (Q-02)

#### Scenario: Duplicate email address with surrounding spaces
- **WHEN** a registered address is sent again with leading and trailing spaces
- **THEN** the API returns HTTP 409, because the API trims the address before the comparison (Q-02)

#### Scenario: Same local part with a different domain
- **WHEN** `user@example.com` is registered and a visitor registers `user@example.org`
- **THEN** the API returns HTTP 201, because the two addresses differ

#### Scenario: Duplicate email address returns no second account
- **WHEN** a duplicate registration returns HTTP 409
- **THEN** the API returns `type: "https://shopflow.example/problems/conflict"` and the account count for that address stays 1

### Requirement: AUTH-003
IF the password has fewer than 8 characters, THEN the API SHALL return HTTP 400 and a field error.

#### Scenario: Short password
- **WHEN** a visitor sends a registration request with a password that has fewer than 8 characters
- **THEN** the API returns HTTP 400 with a field error

#### Scenario: Password of 7 characters
- **WHEN** a visitor registers with a password of 7 characters
- **THEN** the API returns HTTP 400 with `pointer: "/password"`, `code: too_short` and `source: body` (Q-25)

#### Scenario: Password of 8 characters
- **WHEN** a visitor registers with a password of exactly 8 characters
- **THEN** the API returns HTTP 201, because the minimum is inclusive

#### Scenario: Password of 129 characters
- **WHEN** a visitor registers with a password of 129 characters
- **THEN** the API returns HTTP 400 with `pointer: "/password"`, `code: too_long` and `source: body` (Q-01, Q-19)

#### Scenario: Password of only whitespace
- **WHEN** a visitor registers with a password that contains only whitespace characters
- **THEN** the API returns HTTP 400 with `pointer: "/password"`, `code: invalid_format` and `source: body`, because the service rejects a whitespace-only password (Q-01, Q-25)

#### Scenario: Password of 7 Unicode code points
- **WHEN** a visitor registers with a password of 7 Unicode code points that occupies more than 8 bytes
- **THEN** the API returns HTTP 400 with `code: too_short`, because the length is the number of code points and not the number of bytes (Q-01)

#### Scenario: Password of 8 Unicode code points
- **WHEN** a visitor registers with a password of 8 Unicode code points
- **THEN** the API returns HTTP 201, because the code-point count meets the minimum

#### Scenario: Field errors do not reveal the password value
- **WHEN** the API returns a field error for `/password`
- **THEN** the `message` contains no character of the rejected password (NFR-005)

### Requirement: AUTH-004
WHEN a user sends valid credentials, the API SHALL return a token that expires after 60 minutes.

#### Scenario: Valid login
- **WHEN** a user sends valid credentials
- **THEN** the API returns a token that expires after 60 minutes

#### Scenario: Token lifetime is 3600 seconds
- **WHEN** a user logs in with valid credentials
- **THEN** the token has `exp - iat = 3600` and the body has `expiresIn: 3600` (Q-03)

#### Scenario: Login returns HTTP 200
- **WHEN** a user logs in with valid credentials
- **THEN** the API returns HTTP 200 with `accessToken`, `tokenType`, `expiresIn` and `user`

#### Scenario: Wrong password
- **WHEN** a user logs in with a registered email address and a wrong password
- **THEN** the API returns HTTP 401 with `type: "https://shopflow.example/problems/unauthorized"`

#### Scenario: Unknown email address
- **WHEN** a user logs in with an email address that is not registered
- **THEN** the API returns HTTP 401, not HTTP 404

#### Scenario: Failed login bodies are identical
- **WHEN** one login uses an unknown email address and another login uses a registered address with a wrong password
- **THEN** the two responses have the same status, the same `type` and the same `detail: "The email address or the password is incorrect."` (Q-11)

#### Scenario: Login email in a different case with spaces
- **WHEN** a user logs in with the registered address in a different case and with surrounding spaces
- **THEN** the API returns HTTP 200, because the API normalizes the address (Q-02)

#### Scenario: Login password of 129 characters
- **WHEN** a user logs in with a password of 129 characters
- **THEN** the API returns HTTP 400 with `pointer: "/password"` and `code: too_long`, because the login schema has a maximum of 128 characters (Q-19)

#### Scenario: Login password of 1 character
- **WHEN** a user logs in with a password of 1 character
- **THEN** the API returns HTTP 401, because the login minimum is 1 character and the password is wrong (Q-19)

### Requirement: AUTH-005
IF the token is missing, invalid or expired, THEN the API SHALL return HTTP 401 for each protected endpoint.

#### Scenario: Request without a valid token
- **WHEN** a request to a protected endpoint has no token, an invalid token or an expired token
- **THEN** the API returns HTTP 401

#### Scenario: Expired access token
- **WHEN** a request to `GET /auth/me` carries a token whose `exp` is in the past
- **THEN** the API returns HTTP 401 with `type: "https://shopflow.example/problems/unauthorized"`

#### Scenario: Token that expires at the current second
- **WHEN** a request to `GET /auth/me` carries a token whose `exp` equals the current time in seconds
- **THEN** the API returns HTTP 401, because the token is not valid after its expiry

#### Scenario: Token one second before expiry
- **WHEN** a request to `GET /auth/me` carries a token whose `exp` is one second in the future
- **THEN** the API returns HTTP 200

#### Scenario: Token without an expiry claim
- **WHEN** a request to `GET /auth/me` carries a signed token that has no `exp` claim
- **THEN** the API returns HTTP 401

#### Scenario: Bearer scheme with an empty token
- **WHEN** a request to `GET /auth/me` carries the header `Authorization: Bearer` with no token
- **THEN** the API returns HTTP 401

#### Scenario: Every protected endpoint returns 401
- **WHEN** a request with an invalid token reaches any protected endpoint of the contract
- **THEN** the endpoint returns HTTP 401 with the same `Problem` body

### Requirement: AUTH-006
The API SHALL store only a salted hash of each password.

#### Scenario: Password storage
- **WHEN** the API stores an account password
- **THEN** the API stores only a salted hash of the password

#### Scenario: Stored value is not the plain password
- **WHEN** an account is registered with a known password
- **THEN** the stored value in the database differs from that password and contains no readable copy of it

#### Scenario: Two accounts with the same password have different hashes
- **WHEN** two accounts register with the same password
- **THEN** the two stored hashes differ, because each hash uses its own salt

#### Scenario: Salted hash for a 128-character password
- **WHEN** an account registers with a password of exactly 128 characters
- **THEN** the API stores a salted hash of the full password and truncates nothing (Q-01)

#### Scenario: Password is not returned by the API
- **WHEN** an account registers or logs in
- **THEN** no response contains the password, the hash or the salt (AUTH-008, Q-29)

### Requirement: AUTH-007
The API SHALL give the role CUSTOMER to each new account.

#### Scenario: New account role
- **WHEN** the API creates a new account
- **THEN** the API gives the role CUSTOMER to the account

#### Scenario: Client cannot choose the role
- **WHEN** a visitor sends a registration request with the extra field `role: "ADMIN"`
- **THEN** the API returns HTTP 400 with `pointer: "/role"` and `code: unknown_field` (Q-25)

#### Scenario: Role claim in the access token
- **WHEN** a new account registers or logs in
- **THEN** the token contains the claim `role: "CUSTOMER"` (Q-03, Q-10)

#### Scenario: Role after a second login
- **WHEN** a new account logs in a second time
- **THEN** the role is still CUSTOMER, because the API has no path that promotes a role

#### Scenario: Role value is exact
- **WHEN** the API returns the role to a client
- **THEN** the value is the upper-case string `CUSTOMER`, because the field is a closed enum

### Requirement: AUTH-008
WHEN a user sends a valid access token to `GET /auth/me`, the API SHALL return the identity of that user. The identity contains the user ID, the email address and the role. `[M | C,K]`

#### Scenario: Valid token
- **WHEN** a user sends a request to `GET /auth/me` with a valid access token
- **THEN** the API returns HTTP 200 with the user ID, the email address and the role

#### Scenario: Missing token
- **WHEN** a user sends a request to `GET /auth/me` without an access token
- **THEN** the API returns HTTP 401 with the shared error format

#### Scenario: Invalid or expired token
- **WHEN** a user sends a request to `GET /auth/me` with an invalid token or an expired token
- **THEN** the API returns HTTP 401 with the shared error format

#### Scenario: Wrong authorization scheme
- **WHEN** a user sends a request to `GET /auth/me` with an authorization scheme other than `Bearer`
- **THEN** the API returns HTTP 401 with the shared error format

#### Scenario: Tampered token
- **WHEN** a user sends a request to `GET /auth/me` with a token whose signature does not match
- **THEN** the API returns HTTP 401 with the shared error format

#### Scenario: Token with the none algorithm
- **WHEN** a user sends a request to `GET /auth/me` with a token that uses the `none` algorithm
- **THEN** the API returns HTTP 401 with the shared error format

#### Scenario: Response without a password hash
- **WHEN** a user sends a valid access token to `GET /auth/me`
- **THEN** the response contains the user ID, the email address and the role, and no password hash and no other field that derives from a secret

#### Scenario: Identity matches the contract schema
- **WHEN** a user sends a valid access token to `GET /auth/me`
- **THEN** the response body is valid against the `User` schema of `contracts/openapi/api.yaml`

#### Scenario: Identity belongs to the token owner
- **WHEN** two users hold valid tokens and each sends a request to `GET /auth/me`
- **THEN** each response contains the email address and the user ID of that token and never those of the other user

#### Scenario: Identity email is normalized
- **WHEN** a user registered with an address in upper case and with surrounding spaces sends a request to `GET /auth/me`
- **THEN** the response contains the trimmed, lower-cased address (Q-02)

#### Scenario: Identity has no field outside the contract except an additive field
- **WHEN** a user sends a valid access token to `GET /auth/me`
- **THEN** the response contains `id`, `email` and `role`, and any other field is additive and defined by a later contract version (Q-14, Q-29)

#### Scenario: Identity response has no token echo
- **WHEN** a user sends a valid access token to `GET /auth/me`
- **THEN** the response contains no copy of the access token
