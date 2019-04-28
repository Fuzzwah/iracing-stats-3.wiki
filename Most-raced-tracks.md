```
SELECT 
  DISTINCT(t.name),
  COUNT(t.name) 
FROM
  tracks AS t,
  event_result AS er,
  events AS e 
WHERE
  e.subsessionid = er.subsessionid 
  AND t.trackid = e.trackid 
  AND er.custid = 159155 
  AND e.officialsession = 1 
  AND e.evttype = 5 
GROUP BY
  t.name 
ORDER BY
  COUNT(t.name) DESC
``