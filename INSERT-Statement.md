> The `INSERT` command is currently functioning improperly, this issue is #1 in priority to be fixed

The `INSERT` command can be used to insert a single row into a table.

## Syntax
```sql
INSERT
[INTO] table
[(column_name), [column_name,]]
[VALUES (value_list)]
```

## Examples

Inserting a row

```sql
INSERT INTO table (column1, column2) VALUES (value1, value2)
```