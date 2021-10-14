Foram inclusas inicalmente as tabelas  

```sql
CREATE TABLE jplanet_osm_point AS  
  SELECT osm_id, z_order,
       jsonb_strip_nulls( test_osm_to_jsonb(tags), true ) as tags,
       way
  FROM planet_osm_point
  WHERE tags?'addr:housenumber' AND tags?'addr:street'
; -- 13753 rows
------
CREATE VIEW vw01main_jplanet_osm_roads AS
 SELECT osm_id, z_order,
       tags->>'ref' AS ref, tags->>'name' AS name,
       tags->>'alt_name' AS alt_name, tags->>'highway' AS highway_type,
       way
 FROM jplanet_osm_roads
 WHERE tags?'name' AND  tags?'highway'
;
CREATE VIEW vw02count_jplanet_osm_roads AS
 SELECT name, count(*) as n
 FROM vw01main_jplanet_osm_roads
 GROUP BY 1
 ORDER BY 1
;
