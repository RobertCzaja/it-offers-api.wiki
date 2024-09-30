### 30.09.2024
Salary looks like that `17000 - 21000 PLN` - I could think about some stats that checks what is the gap between `from` and `to`. 
***

```sql
select
o.title,
o.technology,
concat(s.amount_from,' - ',s.amount_to,' ',s.currency),
s.employment_type,
string_agg(c.name, ', ') categories,
cmp.name,
cmp.city
from offer o
left join offer_salary os on o.id = os.offer_id
left join salary s on s.id = os.salary_id
left join offer_categories oc on o.id = oc.offer_id
left join category c on c.id = oc.categories_id
left join company cmp on o.company_id = cmp.id
where s.currency = 'PLN'
group by o.title, s.amount_to, s.amount_from, s.currency, o.technology,s.employment_type,cmp.name,cmp.city
order by s.amount_to desc
```