Duplicated values
```sql
SELECT name, COUNT(*) AS occurrences
FROM company
GROUP BY name
HAVING COUNT(*) > 1;
```

```sql
select
    o.created_at,
    o.company_id,
    c.*
from company c
left join offer o on c.id = o.company_id
where name in ('emagine Polska','NFQ','BNY','EPAM Systems','Tamago','Sparkbit spółka z o. o.','Kyotu Technology')
order by o.created_at desc
```