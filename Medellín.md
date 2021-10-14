En wikipedia Q48278


```sql
CREATE TABLE jplanet_osm_polygon AS  
  SELECT osm_id, z_order,
       jsonb_strip_nulls( test_osm_to_jsonb(tags), true ) as tags,
       way
  FROM planet_osm_polygon
  WHERE tags?'divipola' and (tags->'admin_level'='6' OR  tags->'admin_level'='4')
;  -- 1043 rows
```

PS: não incluída a restrição `AND tags->'is_in:country'='Colombia'`  pois existem omissões, or exemplo Páez (Q1391859)  ficou sem.
