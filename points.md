Retomar a padronização com jsonb, e conferir a diferença entre AND e OR ... Ficar com dados parciais para confirmação posicional.

Condição | n | n_distinct
---------|----|----------
housenumber AND street | 13737 | 13229
housenumber OR street |  36536 | 35294

```sql
SELECT count(*) n, COUNT(DISTINCT st_geohash(p.way,9) ) n_distinct
FROM planet_osm_point p INNER JOIN (select way from planet_osm_polygon where osm_id=-120027) t
     ON p.way && t.way AND ST_Intersects(p.way,t.way)
WHERE tags?'addr:housenumber' OR tags?'addr:street'
;
CREATE TABLE jplanet_osm_point AS  
  SELECT osm_id, z_order,
       jsonb_strip_nulls( test_osm_to_jsonb(tags), true ) as tags,
       way
  FROM planet_osm_point
  WHERE tags?'addr:housenumber' OR tags?'addr:street'
;
```

