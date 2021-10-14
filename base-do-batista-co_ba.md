Foram inclusas inicalmente as tabelas  

```sql
CREATE VIEW vw03medellin_jplanet_osm_roads AS
 SELECT r.*
 FROM jplanet_osm_roads r 
   INNER JOIN (select * from jplanet_osm_polygon  where tags->>'name' = 'Medellín' LIMIT 1) m 
    ON r.way && m.way AND  st_intersects(r.way,m.way)
;
CREATE VIEW vw04medellin_jplanet_osm_point AS
 SELECT r.*
 FROM jplanet_osm_point r
   INNER JOIN (select * from jplanet_osm_polygon  where tags->>'name' = 'Medellín' LIMIT 1) m 
    ON r.way && m.way AND  st_intersects(r.way,m.way)
;

------

SELECT COUNT(DISTINCT tags->>'addr:street') FROM vw04medellin_jplanet_osm_point; --   367
-- join de buffer 10m do ponto com buffer 10m da rua de mesmo nome ... Ver se bate.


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
