# SQLBolt Lessons

## SQL Lesson 1: SELECT queries 101

### Select query for a specific columns

```sql
SELECT column, another_column, …
FROM mytable;
```

### Select query for all columns

```sql
SELECT * 
FROM mytable;
```

## SQL Lesson 2: Queries with constraints

### Select query with constraints

```sql
SELECT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR …;
```

#### Numbers Operators

<table><thead><tr><th width="220.79998779296875">Operator</th><th>Condition</th><th>SQL Example</th></tr></thead><tbody><tr><td>=, !=, &#x3C;, &#x3C;=, >, >=</td><td>Standard numerical operators</td><td>col_name != 4</td></tr><tr><td>BETWEEN … AND …</td><td>Number is within range of two values (inclusive)</td><td>col_name BETWEEN 1.5 AND 10.5</td></tr><tr><td>NOT BETWEEN … AND …</td><td>Number is not within range of two values (inclusive)</td><td>col_name NOT BETWEEN 1 AND 10</td></tr><tr><td>IN (…)</td><td>Number exists in a list</td><td>col_name IN (2, 4, 6)</td></tr><tr><td>NOT IN (…)</td><td>Number does not exist in a list</td><td>col_name NOT IN (1, 3, 5)</td></tr></tbody></table>

#### Character Operators

<table><thead><tr><th width="116">Operator</th><th width="356.599853515625">Condition</th><th>Example</th></tr></thead><tbody><tr><td>=</td><td>Case sensitive exact string comparison (<em>notice the single equals</em>)</td><td>col_name = "abc"</td></tr><tr><td>!= or &#x3C;></td><td>Case sensitive exact string inequality comparison</td><td>col_name != "abcd"</td></tr><tr><td>LIKE</td><td>Case insensitive exact string comparison</td><td>col_name LIKE "ABC"</td></tr><tr><td>NOT LIKE</td><td>Case insensitive exact string inequality comparison</td><td>col_name NOT LIKE "ABCD"</td></tr><tr><td>%</td><td>Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE)</td><td>col_name LIKE "%AT%"<br>(matches "AT", "ATTIC", "CAT" or even "BATS")</td></tr><tr><td>_</td><td>Used anywhere in a string to match a single character (only with LIKE or NOT LIKE)</td><td>col_name LIKE "AN_"<br>(matches "AND", but not "AN")</td></tr><tr><td>IN (…)</td><td>String exists in a list</td><td>col_name IN ("A", "B", "C")</td></tr><tr><td>NOT IN (…)</td><td>String does not exist in a list</td><td>col_name NOT IN ("D", "E", "F")</td></tr></tbody></table>

## SQL Lesson 4: Filtering and sorting Query results

### Select query with unique results

* Distinct: Quitar duplicados que sean idénticos

```sql
SELECT DISTINCT column, another_column, …
FROM mytable
WHERE condition(s);
```

### Select query with ordered results

```sql
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC;
```

### Select query with limited rows

* Limit: sirve para definir cuantos rows, quiere que aparezcan
* Offset: para indicar cuando debe empezar a contar los rows

```sql
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

### INNER JOIN

It is a process that matches rows from the first table and the second table which have the same key (as defined by the ON constraint) to create a result row with the combined columns from both tables.

```sql
SELECT column, another_table_column, …
FROM mytable
INNER JOIN another_table 
    ON mytable.id = another_table.id
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

### OUTER JOINS

* LEFT JOIN simply includes rows from A regardless of whether a matching row is found in B.
* RIGHT JOIN is the same, but reversed, keeping rows in B regardless of whether a match is found in A.
* FULL JOIN simply means that rows from both tables are kept, regardless of whether a matching row exists in the other table.

```sql
SELECT column, another_column, …
FROM mytable
LEFT/RIGHT/FULL JOIN another_table 
    ON mytable.id = another_table.matching_id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

### NULL

```sql
SELECT column, another_column, …
FROM mytable
INNER/LEFT/RIGHT/FULL JOIN another_table 
    ON mytable.id = another_table.matching_id
WHERE column IS/IS NOT NULL
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

### Queries with expressions

You can also use expressions to write more complex logic on column values in a query. These expressions can use mathematical and string functions along with basic arithmetic to transform values when the query is executed

```sql
SELECT col_expression AS expr_description, …
FROM mytable;
```

For example;

```sql
SELECT particle_speed / 2.0 AS half_particle_speed
FROM physics_data
WHERE ABS(particle_position) * 10.0 > 500;
```

Regular columns and even tables can also have aliases

```sql
SELECT column AS better_column_name, …
FROM a_long_widgets_table_name AS mywidgets
INNER JOIN widget_sales
  ON mywidgets.id = widget_sales.widget_id;
```
