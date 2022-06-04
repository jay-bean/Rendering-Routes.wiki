# Schema of the PostgresQL database
![](https://i.imgur.com/zBjfAfG.png)

# ``Users``
| Column Name | Data Type     | Details          |
|-------------|---------------|------------------|
| id          | integer       | (PK), not null   |
| username    | string        | not null, unique |
| password    | string.binary | not null         |
| email       | string        | not null, unique |
| biography   | string        | optional         |

# ``Crags``
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   | (PK), not null   |
| name        | string    | not null, unique |
| location    | string    | not null         |
| description | text      | not null         |
| imgUrl      | string    | optional         |
| userId      | integer   | (FK), not null   |

# ``Routes``
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   | (PK), not null   |
| name        | string    | not null, unique |
| description | text      | not null         |
| imgUrl      | string    | optional         |
| difficulty  | string    | not null         |
| type        | string    | not null         |
| height      | integer   | not null         |
| protection  | string    | not null         |
| userId      | integer   | (FK), not null   |
| cragId      | integer   | (FK), not null   |

# ``Reviews``
| Column Name | Data Type | Details        |
|-------------|-----------|----------------|
| id          | integer   | (PK), not null |
| title       | string    | not null       |
| description | string    | not null       |
| rating      | integer   | not null       |
| userId      | integer   | (FK), not null |
| routeId     | integer   | (FK), not null |

# ``climbList``
| Column Name | Data Type | Details        |
|-------------|-----------|----------------|
| id          | integer   | (PK), not null |
| userId      | integer   | (FK), not null |
| routeId     | integer   | (FK), not null |
| haveClimbed | boolean   | not null       |