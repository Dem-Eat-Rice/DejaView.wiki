The DejaView API is organized around REST. The API has predictable resource
oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded
responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Dreams](#dreams)
- [Fragments](#fragments)
- [Images](#images)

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
- [Retrieve User Dreams](#retrieve-user-dreams) - `GET /api/users/<int:id>/dreams`
- [Retrieve User Fragments](#retrieve-user-fragments) - `GET /api/users/<int:id>/fragments`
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
| `name`        | `string` | Desired `name` of the new user  | required                     |
| `email`           | `string` | Desired `email` of the new user     | required, unique                    |
| `password`        | `string` | Desired `password` of the new user  | required                     |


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

_Returns dreams specified by user id provided in URL_

#### `GET /api/users/:id/dreams`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns an array of [dream object](#dream-object)s.

---

### Retrieve User Fragments

_Returns fragments specified by user id provided in URL_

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
- [Retrieve a Single Dream](#retrieve-a-single-dream) - `GET /api/dreams/:id`
- [Retrieve all fragments for a Single Dream](#retrieve-all-fragments-for-a-single-dream) - `GET /api/dreams/:id/fragments`
- [Retrieve the dreamer of a Single Dream](#retrieve-the-dreamer-of-a-single-dream) - `GET /api/dreams/:id/dreamer`
- [Create a Dream](#create-a-dream) - `POST /api/dreams`
- [Edit a Dream](#edit-a-dream) - `PUT /api/dreams/:id`
- [Delete a Dream](#delete-a-dream) - `DELETE /api/dreams/:id`

---

### Retrieve All Dreams

_Retrieves all the dreams_

#### `GET /api/dreams`

#### Returns

Returns an array of [dream object](#dream-object)s if successful, and returns
an [errors object](#errors-object) otherwise

---

### Retrieve a Single Dream

_Retrieves a single dream with the specified id_

#### `GET /api/dreams/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the dream to retrieve | required |

#### Returns

Returns a [dream object](#dream-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Retrieve all Fragments for a Single Dream

_Retrieves all fragment objects within a dream with the specified id_

#### `GET /api/dreams/:id/fragments`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the dream whose fragments are to be retrieved | required |

#### Returns

Returns a [fragment object](#fragment-object)s if successful, and returns
an [errors object](#errors-object) otherwise

---

### Create a Dream

_Creates a new dream_

#### `POST /api/dreams`

#### Body Parameters

| Parameter        |        Type        | Description                               | Notes    |
| :--------        | :----------------: | :---------------------------------------- | :------- |
| `title`     |     `string`       | `title` of the dream being created   | required |
| `keywords`       |     `string`       | `keywords` of the dream being created     | required |
| `notes`    |     `text`         | `notes` of the dream being created  | required |
| `created_at`       |     `datetime`       | `date & time` of the dream being created     | required |
| `updated_at`       |     `datetime`       | `date & time` of the dream being created     | required |

#### Returns

Returns the created [dream object](#dream-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Edit a Dream

_Edits an existing dream that the current user is the dreamer of, **requires authentication with a_
_cookie**_

#### `PUT /api/dreams/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the dream to edit | required |

#### Body Parameters

| Parameter       |        Type        | Description                              | Notes    |
| :--------       | :----------------: | :--------------------------------------- | :------- |
| `title`    |     `string`       | `title` of the dream being edited   | required |
| `keywords`       |     `string`       | `keywords` of the dream being created     | required |
| `notes`   |     `text`         | `notes` of the dream being edited  | required |

#### Returns

Returns the edited [dream object](#dream-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Delete a Dream

_Deletes an existing dream the current user is the dreamer of, **requires authentication with a_
_cookie**_

#### `DELETE /api/dreams/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the dream to edit | required |

#### Returns

Returns a [success message](#success-message) if successful, and returns an [errors object](#errors-object) otherwise.

---

## Fragments

Endpoints for the `Fragments` resource:

- `Fragments`
  - [Retrieve All Fragments](#retrieve-all-fragments) - `GET /api/fragments`
  - [Retrieve a Single Fragment](#retrieve-a-single-fragment) - `GET /api/fragments/:id`
  - [Create a Fragment](#create-an-fragment) - `POST /api/fragments`
  - [Edit a Fragment](#edit-an-fragment) - `PUT /api/fragments/:id`
  - [Delete a Fragment](#delete-an-fragment) - `DELETE /api/fragments/:id`

---

### Retrieve All Fragments

_Retrieves all the fragments_

#### `GET /api/fragments`

#### Returns

Returns an array of [fragment object](#fragment-object)s if successful, and returns an [errors object](#errors-object) otherwise

---

### Retrieve a Single Fragment

_Retrieves a single fragment with the specified id_

#### `GET /api/fragments/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the fragment to retrieve | required |

#### Returns

Returns an [fragment object](#fragment-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Create a Fragment

_Create a new event_

#### `POST /api/fragments`

#### Body Parameters

| Parameter        |        Type        | Description                               | Notes    |
| :--------        | :----------------: | :---------------------------------------- | :------- |
| `title`     |     `string`       | `title` of the fragment being created   | required |
| `emotions`    |     `string`         | `emotions` of the fragment being created  | required |
| `setting`       |     `string`       | `setting` of the fragment being created     | required |
| `description`       |     `text`       | `description` of the fragment being created     | required |

#### Returns

Returns the created [fragment object](#fragment-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Edit a Fragment

_Edits an existing fragment that the current user is the user of, **requires authentication with a_
_cookie**_

#### `PUT /api/fragments/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the fragment to edit | required |

#### Body Parameters

| Parameter        |        Type        | Description                               | Notes    |
| :--------        | :----------------: | :---------------------------------------- | :------- |
| `title`     |     `string`       | `title` of the fragment being created   | required |
| `emotions`    |     `string`         | `emotions` of the fragment being created  | required |
| `setting`       |     `string`       | `setting` of the fragment being created     | required |
| `description`       |     `text`       | `description` of the fragment being created     | required |

#### Returns

Returns the edited [fragment object](#fragment-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Delete a Fragment

_Deletes an existing fragment of that the current user is the leader of the dream that is hosting the fragment, **requires authentication with a_
_cookie**_

#### `DELETE /api/fragments/:id`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :------------------------   | :------- |
| `id`      | `ID` | `id` of the fragment to delete | required |

#### Returns

Returns a [success message](#success-message) if successful, and returns an [errors object](#errors-object) otherwise.

---

## Objects

### Current User Object

```json
{
  "id": 1,
  "username": "Jimmy",
  "email": "jimmy@dejaview.com"
}
```

### User Object

```json
{
  "id": 2,
  "username": "Walker",
  "email": "walker@dejaview.com"
}
```

### Success Message

```json
{
  "message": "success"
}
```

### Logged Out Message

```json
{
  "message": "User logged out"
}
```

### Errors Object

```json
{
  "errors": "errors message here"
}
```

### Dream Object

```json
{
  "id": 41,
  "title": "Jan30 Dream",
  "keywords": "wonder",
  "notes": "car, friend, convenience store, motorcycle, parking lot",
  "user_id": 4,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
}
```

### Fragment Object

```json
{
  "id": 23,
  "title": "parking lot",
  "emotions": "carefree",
  "setting": "nighttime parking lot",
  "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras sed libero quam. In in porta sem, nec bibendum neque. Quisque nec turpis et     libero condimentum tincidunt id eget risus. Aenean lacinia ex quis suscipit maximus. In consequat, arcu a mollis commodo, metus tellus dapibus felis, eu    mattis ipsum elit a risus. Mauris tempor tincidunt ex et ullamcorper. Cras faucibus mauris vel dolor volutpat fringilla.",
  "user_id": 1,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
}
```