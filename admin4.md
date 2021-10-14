OSM admin_level 4

```sql
SELECT tags->'ISO3166-2' 
FROM planet_osm_polygon
WHERE tags?'ISO3166-2' AND tags->'boundary'='administrative' AND tags->'admin_level'='4';
----
SELECT tags->'DANE:departamento' AS dane_state_cod,       tags->'divipola' as loc_id,
       tags->'name' AS name,                              tags->'wikidata' AS wikidata_id,
       tags->'DANE:area' as area 
FROM planet_osm_polygon
WHERE tags?'DANE:departamento'  AND tags->'boundary'='administrative' AND tags->'admin_level'='6'
ORDER BY (tags->'DANE:departamento')::int, tags->'divipola';  -- 898 rows
```

dane_state_cod | loc_id |               name               | wikidata_id |   area   
----------------|--------|----------------------------------|-------------|----------
5              | 05002  | Abejorral                        |             | 497.00
5              | 05004  | Abriaquí                         |             | 293.00
 5              | 05021  | Alejandría                       |             | 151.00
 5              | 05030  | Amagá                            |             | 85.00
 5              | 05031  | Amalfi                           |             | 1224.00
 5              | 05034  | Andes                            |             | 449.00
 5              | 05036  | Angelópolis                      |             | 87.00
 5              | 05040  | Anorí                            |             | 1447.00
 5              | 05045  | Apartadó                         |             | 607.00
 5              | 05055  | Argelia                          |             | 257.00
 5              | 05059  | Armenia                          | Q934767     | 111.00
 5              | 05079  | Barbosa                          |             | 208.00
 5              | 05086  | Belmira                          |             | 279.00
 5              | 05088  | Bello                            |             | 151.00
 5              | 05091  | Betania                          | Q1578748    | 170.00
 5              | 05093  | Betulia                          | Q426415     | 255.00
 5              | 05101  | Ciudad Bolívar                   | Q1392639    | 285.00
 ...              | ...  | ...                          |   ...          | ...
 95             | 95015  | Calamar                          | Q2430564    | 16200
 95             | 95200  | Miraflores                       |             | 
 97             | 97001  | Mitú                             | Q130242     | 16422
 97             | 97161  | Carurú                           | Q1655130    | 6982
 97             | 97666  | Taraira                          | Q1655173    | 6619
 99             | 99001  | Puerto Carreño                   | Q130304     | 12409
 99             | 99524  | La Primavera                     | Q941906     | 21420
 99             | 99624  | Santa Rosalía                    | Q1655146    | 3937
 99             | 99773  | Cumaribo                         | Q255288     | 65193
