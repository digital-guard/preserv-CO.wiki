Jurisdições e suas tags:
* [[admin6]]
* [[admin4]]
* [[roads]]

------

```sql
CREATE TABLE jplanet_osm_polygon AS  
  SELECT osm_id, z_order,
       jsonb_strip_nulls( test_osm_to_jsonb(tags), true ) as tags,
       way
  FROM planet_osm_polygon
  WHERE (tags?'divipola' and tags->'admin_level'='6') 
        OR (tags?'ISO3166-2' AND tags->'boundary'='administrative' AND tags->'admin_level'='4')
;  -- 1043 + 32 rows
```

PS: não incluída a restrição `AND tags->'is_in:country'='Colombia'`  pois existem omissões, or exemplo Páez (Q1391859)  ficou sem.

-----

Lembretes

* https://github.com/OSMBrasil/stable/blob/master/src/install/prepare03-loadDatasetsOnce.sql
* ...

