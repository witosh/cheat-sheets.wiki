# Sprawdzenie zawieszonej sesji dla warunku konkretnej maszyny (może byc user)
```sql
select * from v$session where machine = 'machine_name' and sql_exec_start is not null order by sql_exec_start;
```

# Sparwdzenie działającyh jobów i jego sesji:
```sql
select * from v$session where sid in (select sid from dba_jobs_running);
/
select * from dba_jobs where job in (select job from dba_jobs_running);
```

# Search by aggregation data
This is what the HAVING clause is intended for: filtering data on your aggregation.

```sql
SELECT user
      ,COUNT(DISTINCT state)
  FROM temp_table
 GROUP BY user
HAVING COUNT(DISTINCT state) > 1;
```
Example 2
If the HAVING clause makes you uncomfortable, then you could do this nesting queries as you showed, with just a small tweak.

```sql
SELECT user
  FROM (SELECT user
              ,COUNT(DISTINCT state) AS state_cnt
          FROM temp_table
         GROUP BY user) t
 WHERE state_cnt > 1;
```

Source: https://stackoverflow.com/questions/46869442/how-to-count-distinct-values-from-a-table-in-oracle