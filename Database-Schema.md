# Schema for PostgresQL using SQLAlchemy ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `email`           | string    | not null, unique          |
| `hashed_password` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- unique constraint on `username`
- unique constraint on `email`
- SQLAlchemy `Groups` `relationship` via `Users_Groups` table
- SQLAlchemy `Events` `relationship` via `RSVPs` table
  
## `Dreams`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | unique                         |
| `notes`              | text      |                                |
| `keywords`           | string    |                                |
| `dreamer_id`         | integer   | not null, foreign key          |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

- `leader_id` references `Users` table as a `foreign key`
- unique constraint on `group_name`
- SQLAlchemy `Users` `relationship` via `Users_Groups` table
- SQLAlchemy `Events` `relationship`
  
## `Fragments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    |                                |
| `setting`         | string    |                                |
| `emotions`        | string    |                                |
| `description`     | text      |                                |
| `user_id`         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `group_id` references `Groups` table as a `foreign key`
- unique constraint on `event_name`
- SQLAlchemy `Groups` `relationship`
- SQLAlchemy `Comments``relationship`
- SQLAlchemy `Users` `relationship` via `RSVPs` table

## `Dreams_Fragments` (JOINS Dreams & Fragments)

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `dream_id`        | integer   | not null, foreign key          |
| `fragment_id`     | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `user_id` references `Users` table as a `foreign key`
- `event_id` references `Events` table as a `foreign key`
- SQLAlchemy `Users` `relationship`
- SQLAlchemy `Events` `relationship`

## `Images`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `image_url`       | string    | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `user_id` references `Users` table as a `foreign key`
- `event_id` references `Events` table as a `foreign key`
- SQLAlchemy `Users` `relationship`
- SQLAlchemy `Events` `relationship`

## `Fragments_Images`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `fragment_id`     | integer   | not null, foreign key          |
| `image_id`        | integer   | not null, foreign key          |

- `user_id` references `Users` table as a `foreign key`
- `group_id` references `Groups` table as a `foreign key`
- SQLAlchemy `Users` `relationship`
- SQLAlchemy `Groups` `relationship`

## `Visual Representation of Schema`
![Database schema visual](https://www.dropbox.com/s/ldg4s6fm84jefsp/Screen%20Shot%202021-02-01%20at%2011.25.52%20AM.png?raw=1)
