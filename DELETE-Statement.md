The `SELECT` command can be used to select certain aspects of a table.

## Syntax
```sql
DELETE
FROM [table]
[WHERE condition(s)]
```

## Examples

Delete all rows

```sql
DELETE FROM table
```

Delete selected rows

```sql
DELETE FROM table WHERE column = 'value'
```