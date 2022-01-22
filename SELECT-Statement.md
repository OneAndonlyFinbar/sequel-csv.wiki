The `SELECT` command can be used to select certain aspects of a table.

## Syntax
```sql
SELECT
[ALL | COLUMN | AGGREGATE_FUNCTION]
[AS alias]
[FROM table]
[WHERE condition(s)]
```

## Compatibility

Aggregate Functions

| Name   | Description                  |
|--------|------------------------------|
| MAX()  | Maximum value for column     |
| MIN()  | Minimum value for column     |
| SUM()  | Sum value for column         |
| COUNT()| Row count                    |
| STDEV()| Column Standard Deviation    |
| AVG()  | Column Average               |


## Examples

Selecting all rows

```sql
SELECT * FROM users
```

Select single column

```sql
SELECT money FROM users
```

Selecting maximum value in `money` column

```sql
SELECT MAX(money) FROM users
```

Selecting maximum value in `money` column `WHERE` user is above level 10

```sql
SELECT MAX(money) FROM users WHERE level > 10
```

Aliasing column `userId` to `id`

```sql
SELECT userId AS id FROM users WHERE userId = 5
```

Aliasing maximum `userId` column to `highestUserId

```sql
SELECT max(userId) AS highestUserId FROM users
```