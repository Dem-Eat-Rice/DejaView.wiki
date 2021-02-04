The Codezvous API is organized around REST. The API has predictable resource
oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded
responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Dreams](#dreams)
- [Fragments](#fragments)
- [Images](#images)
- [Dreams_Fragments](#dreams_fragments)
- [Fragments_Images](#fragments_images)

---

## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /api/auth/login`
- [Sign Up](#sign-up) - `POST /api/auth/signup`
- [Log Out](#log-out) - `GET /api/auth/logout`
- [Authenticate](#authenticate) - `GET /api/auth`
- [Unauthorized](#unauthorized) - `GET /api/auth/unauthorized`
- [Retrieve All Users](#retrieve-all-users) - `GET /api/users`
- [Retrieve Single User](#retrieve-single-user) - `GET /api/users/<int:id>`
- [Retrieve User Dreams](#retrieve-user-groups) - `GET /api/users/<int:id/dreams>`
- [Retrieve User Fragments](#retrieve-user-events) - `GET /api/users/<int:id/fragments>`
---

### Log In

_Logs an existing user into the application_

#### `POST /api/auth/login`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `email`      | `string` | `email` of the user logging in               | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an [errors object](#errors-object) otherwise.

---

### Sign Up

_Creates a new user and logs them into the application_

#### `POST /api/auth/signup`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `name    `        | `string  ` | Desired `name` of the new user    | required                     |
| `email`           | `string` | Desired `email` of the new user     | required, unique                    |
| `hashed_password`        | `string` | Desired `password` of the new user  | required                     |


#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an [errors object](#errors-object) otherwise.

---

### Log Out

_Logs out the current user_

#### `GET /api/auth/logout`

#### Returns

Returns a [logged out](#logged-out-message) message.

---

### Authenticate

_Authenticates a user_

#### `GET /api/auth/`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |


#### Returns

Returns a [current user object](#current-user-object) if successful, and returns an [errors object](#errors-object)
otherwise.

---

### Unauthorized

_Returns unauthorized JSON when flask-login authentication fails_

#### `GET /api/auth/unauthorized`

#### Returns

Returns an [errors object](#errors-object).

---

### Retrieve All Users

_Returns all users stored in the database._

#### `GET /api/users`

#### Returns

Returns an array of [user object](#user-object)s.

---

### Retrieve Single User

_Returns user specified by id provided in URL_

#### `GET /api/users/:id`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns a [user object](#user-object).


---

### Retrieve User Dreams

_Returns groups specified by user id provided in URL_

#### `GET /api/users/:id/dreams`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns an array of [dream object](#dream-object)s.

---

### Retrieve User Fragments

_Returns events specified by user id provided in URL_

#### `GET /api/users/:id/fragments`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns an array of [fragment object](#fragment-object)s.

---

## Dreams

Endpoints for the `Dreams` resource:

- [Retrieve All Dreams](#retrieve-all-dreams) - `GET /api/dreams`
- [Retrieve a Single Dream](#retrieve-a-single-dream) - `GET /api/dream/:id`
