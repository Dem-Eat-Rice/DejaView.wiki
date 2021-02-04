# User Routes

## `/login`

Log In Page

### API Routes Used

- [`POST /api/auth/login`](./API-Documentation#log-in)

## `/signup`

Sign Up Page

### API Routes Used

- [`POST /api/auth/signup`](./API-Documentation#sign-up)

## `/`

Authentication not required to access

Navigation bar, search bar, list of groups, list of events

### API Routes Used

- [`GET /api/users/:id/dreams`](./API-Documentation#retrieve-user-dreams)
- [`GET /api/users/:id/fragments`](./API-Documentation#retrieve-user-fragments)

## `/dreams/:id`

Navigation bar, details for specified dream, dream edit form, dream
delete button

### API Routes Used

- [`GET /api/dreams/:id`](./API-Documentation#retrieve-a-single-dream)
- [`DELETE /api/dreams/:id`](./API-Documentation#delete-a-dream)
- [`PUT /api/dreams/:id`](./API-Documentation#edit-a-dream)
- [`POST /api/dreams/:id/`](./API-Documentation#create-a-dream)
- [`POST /api/dreams/:id/fragments`](./API-Documentation#create-a-dream-fragment)

## `/dreams/create`

Navigation bar, Create Dream form

### API Routes Used

- [`POST /api/dreams/create`]

## `/fragments/:id`

Navigation bar, details for specified fragment, fragment edit form, fragment
Delete button

### API Routes Used

- [`GET /api/fragments/:id`](./API-Documentation#retrieve-a-single-fragment)
- [`DELETE /api/fragments/:id`](./API-Documentation#delete-a-fragment)
- [`PUT /api/fragments/:id`](./API-Documentation#edit-a-fragment)
- [`POST /api/dreams/:id/fragments`](./API-Documentation#rsvp-for-a-fragment)

## `/fragments/create`

Navigation bar, Create fragment form

### API Routes Used

- [`POST /api/dreams/:id/fragments`]

