

## Preparo SQL

```sql
create extension IF NOT EXISTS hstore;  -- do make osm
create extension IF NOT EXISTS unaccent;
create schema    IF NOT EXISTS lib;  -- lib geral, que não é public mas pode fazer drop/create sem medo.

CREATE or replace FUNCTION lib.osm_to_jsonb_remove() RETURNS text[] AS $f$
   SELECT array['osm_uid','osm_user','osm_version','osm_changeset','osm_timestamp'];
$f$ LANGUAGE SQL IMMUTABLE;

CREATE or replace FUNCTION lib.osm_to_jsonb(
  p_input text[], p_strip boolean DEFAULT false
) RETURNS jsonb AS $f$
  SELECT CASE WHEN p_strip THEN jsonb_strip_nulls(x,true) ELSE x END
  FROM (
    SELECT jsonb_object($1) - lib.osm_to_jsonb_remove()
  ) t(x)
$f$ LANGUAGE sql IMMUTABLE;

CREATE or replace FUNCTION lib.osm_to_jsonb(
  p_input public.hstore, p_strip boolean DEFAULT false
) RETURNS jsonb AS $f$
  SELECT CASE WHEN p_strip THEN jsonb_strip_nulls(x,true) ELSE x END
  FROM (
    SELECT hstore_to_jsonb_loose($1) - lib.osm_to_jsonb_remove()
  ) t(x)
$f$ LANGUAGE sql IMMUTABLE;

CREATE or replace FUNCTION lib.name2lex_pre(
  p_name       text                  -- 1
  ,p_normalize boolean DEFAULT true  -- 2
  ,p_cut       boolean DEFAULT true  -- 3
  ,p_unaccent  boolean DEFAULT false -- 4
) RETURNS text AS $f$
   SELECT
      CASE WHEN p_unaccent THEN lower(unaccent(x)) ELSE x END
   FROM (
     -- old    SELECT CASE WHEN p_normalize THEN stable.normalizeterm2($1,p_cut) ELSE $1 END
     SELECT CASE WHEN p_normalize THEN $1 ELSE $1 END
    ) t(x)
$f$ LANGUAGE SQL IMMUTABLE;


CREATE or replace FUNCTION lib.name2lex(
  p_name       text                  -- 1
  ,p_normalize boolean DEFAULT true  -- 2
  ,p_cut       boolean DEFAULT true  -- 3
  ,p_flag      boolean DEFAULT false -- 4
) RETURNS text AS $f$
  SELECT trim(replace(
    regexp_replace(
      lib.name2lex_pre($1,$2,$3,$4),
      E' d[aeo] | d[oa]s | com | para |^d[aeo] | / .+| [aeo]s | [aeo] |\-d\'| d\'|[\-\' ]',
      '.',
      'g'
    ),
    '..',
    '.'
  ),'.')
$f$ LANGUAGE SQL IMMUTABLE;


CREATE or replace FUNCTION lib.rota_tags2lexname(p_tags jsonb) RETURNS text AS $f$
  SELECT x FROM (
    SELECT lib.name2lex(coalesce(p_tags->>'official_name',p_tags->>'name'),true,true,true)
  ) t(x) WHERE substring(x,1,7) IN ('rodovia','estrada')
$f$ LANGUAGE SQL IMMUTABLE;

-------
CREATE TABLE jplanet_osm_roads AS  
  SELECT osm_id, z_order,
       jsonb_strip_nulls( lib.osm_to_jsonb(tags), true ) as tags,
       way
  FROM planet_osm_roads;  -- 60246 rows, 1 minute.
  
-------------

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
-- select * from vw02count_jplanet_osm_roads order by n desc, name; -- 2441 rows
```

name                            |  n  
-----------------------------------------------------------|-----
Panamericana                                              | 340
 Carrera 5                                                 | 323
 Calle 5                                                   | 305
 Carrera 4                                                 | 256
 Carrera 10                                                | 240
 Avenida Circunvalar                                       | 225
 Calle 10                                                  | 221
 Autopista Medellín-Bogotá                                 | 208
 Troncal Central                                           | 207
 Carrera 1                                                 | 199
 Avenida Carrera 7                                         | 197
 Calle 13                                                  | 197
 Carrera 3                                                 | 196
 Autopista Norte                                           | 192
 Avenida Carrera 72                                        | 191
 Carrera 6                                                 | 182
 Carrera 8                                                 | 181
 Carrera 9                                                 | 178
 Carrera 7                                                 | 176
 Troncal Central del Norte                                 | 176
 Carrera 2                                                 | 174
 Ruta del Sol                                              | 165
 Carrera 43A                                               | 160
 Avenida Carrera 19                                        | 159
 Carrera 65                                                | 152
 Avenida Carrera 14                                        | 146
 Carrera 48                                                | 141
 Vía Bogota - Villavicencio                                | 140
 Avenida Calle 26                                          | 139
 Avenida de las Americas                                   | 139
 Carrera 11                                                | 139
 Carrera 52                                                | 138
 Vía al Mar                                                | 138
 Carrera 16                                                | 137
 Avenida Carrera 30                                        | 132
 Calle 1                                                   | 132
... |...
 Via Yumbo - San Marcos                                    |   1
 Vía Zarzal - La Víctoria                                  |   1
 Vía Zipaquira - Nemocon                                   |   1
 Vía Zipaquirá Pacho                                       |   1
 Villaviencio Pachaquiaro                                  |   1
 Zapatoca-Betulia                                          |   1
 Ziruma                                                    |   1
 Zona Ampliacion Vía Transversal 13                        |   1

