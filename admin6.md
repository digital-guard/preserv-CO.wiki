OSM admin_level 6

```sql
SELECT tags->'DANE:departamento' AS dane_state_cod, tags->'name' AS name, tags->'wikidata' AS wikidata_id, tags->'divipola' as loc_id, tags->'DANE:area' as area
-- divipola is a DANE code, P7325 
FROM planet_osm_polygon
WHERE tags?'DANE:departamento'  AND tags->'boundary'='administrative' AND tags->'admin_level'='6'
ORDER BY (tags->'DANE:departamento')::int;
```

* `DANE:departamento`. Exemplo "DANE:departamento"=>"13"
* `name`. "name"=>"San Pablo"

Outros: "is_in:country"=>"Colombia", "is_in:state"=>"Bolívar", "admin_level"=>"6", "entidad_te"=>"Cabecera Municipal", "wikipedia"=>"es:San Pablo (Bolívar)", "wikidata"=>"Q1440762", "DANE:area"=>"1977.00", "divipola"=>"13670", "objectid"=>"4218"

Na Wikipedia espanhol: Departamento de Bolívar, San Pablo Sur de Bolívar es un municipio de Colombia.

