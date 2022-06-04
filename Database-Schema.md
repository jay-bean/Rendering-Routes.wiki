Schema of the PostgresQL database
![](https://i.imgur.com/FxtXPFP.png)

# ``Users``
| Column Name | Data Type     | Details          |
|-------------|---------------|------------------|
| id          | integer       | (PK), not null   |
| username    | string        | not null, unique |
| password    | string.binary | not null         |
| email       | string        | not null, unique |
| biography   | string        | optional         |