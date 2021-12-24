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

---- to export, check distribution:
select *
from hcode_distribution_reduce_recursive_raw(geocode_distribution_generate('jplanet_osm_point',true,'way'), 1, 2, 750, 8000, 3) t;
-- osm_load('jplanet_osm_point')
-- ... roda ingest.publication normal
```


 hcode | n_items | mdn_items | n_keys |
-------|---------|-----------|--------|
 6r    |      13 |        13 |      1 | 
 d2    |    1822 |        45 |     13 | 
 d2f1v |     887 |       887 |      1 | 
 d2f1y |    1194 |      1194 |      1 | 
 d2g   |     991 |         7 |     20 | 
 d2g6  |    2824 |        99 |     15 | 
 d2g66 |    1114 |      1114 |      1 | 
 d3    |    2171 |        24 |     16 | 
 d34   |    1254 |         6 |     29 | 
 d3h14 |    1123 |      1123 |      1 | 
 d4    |      10 |        10 |      1 | 
 d6    |     350 |       350 |      1 | 

-----

## Endereços rurais

Exemplo: em https://github.com/digital-guard/preservCutGeo-CO2021/tree/main/data/_pk004/geoaddress

ver https://github.com/digital-guard/preserv-CO/blob/main/docs/es/guia.md
