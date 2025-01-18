Duplicated values
```sql
SELECT name, COUNT(*) AS occurrences
FROM company
GROUP BY name
HAVING COUNT(*) > 1;
```