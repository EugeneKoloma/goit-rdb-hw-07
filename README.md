# Home Work 7

## Task 1

```sql
USE mydb;

SELECT o.id, o.`date`, YEAR(o.`date` ), MONTH(o.`date` ), DAY(o.`date`)
FROM orders o;
```

![Query 1.1 Result](./p1.1.png)

## Task 2

```sql
USE mydb;

SELECT o.id, o.`date` as original_date, ADDDATE(o.`date`, INTERVAL 1 DAY) as new_date
FROM orders o;
```

![Query 2.1 Result](./p2.1.png)

## Task 3

```sql
USE mydb;

SELECT o.id, o.`date` as original_date, UNIX_TIMESTAMP(o.`date` ) as timestamp_seconds
FROM orders o;
```

![Query 3.1 Result](./p3.1.png)

## Task 4

```sql
USE mydb;

SELECT COUNT(*) AS rows_count
FROM orders o
WHERE date BETWEEN '1996-07-10 00:00:00' AND '1996-10-08 00:00:00';
```

![Query 4.1 Result](./p4.1.png)

## Task 5
```sql
USE mydb;

SELECT 
    id, 
    o.`date`, 
    JSON_OBJECT('id', id, 'date', date) AS json_data
FROM orders o;
```

![Query 4.1 Result](./p5.1.png)