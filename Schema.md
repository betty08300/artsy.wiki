### Users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### Products
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| title       | string    | not null                       |
| description | string    | not null                       |
| price       | integer   | not null, indexed              |
| images      | string[]  | not null                       |
| who         | string    | not null                       |
| what        | string    | not null                       |
| when        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### Comments / Reviews
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| product_id  | integer   | not null, indexed, foreign_key |
| body        | text      | not null                       |
| rating      | integer   | not null, range(0 - 5)         |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### Shopping Cart Items
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| product_id  | integer   | not null, indexed, foreign_key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
