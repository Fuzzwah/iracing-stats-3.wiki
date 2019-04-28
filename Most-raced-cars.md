```
SELECT 
  DISTINCT(c.name),
  COUNT(c.name) 
FROM
  cars AS c,
  event_result AS er,
  events AS e 
WHERE
  e.subsessionid = er.subsessionid 
  AND c.carid = er.carid 
  AND er.custid = 159155 
  AND e.officialsession = 1 
  AND e.evttype = 5 
GROUP BY
  c.name 
ORDER BY
  COUNT(c.name) DESC
```