

```sql
CREATE TABLE jplanet_osm_point AS  
  SELECT osm_id, z_order,
       jsonb_strip_nulls( test_osm_to_jsonb(tags), true ) as tags,
       way
  FROM planet_osm_point
  WHERE tags?'addr:housenumber' AND tags?'addr:street'
; -- 13753 rows
```