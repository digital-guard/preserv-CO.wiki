Ver [OSM/Colombia Guide for mapping#Addresses](https://wiki.openstreetmap.org/wiki/Colombia/Guide_for_mapping#Addresses) para nomenclatura e detalhes. A seguir nomes de coluna convencionados pelos modelos de dados AddressForAll.

**Volumetria**:
```
SELECT city, street_name>'' as has_street, housenumber>'' as has_num, COUNT(*) n FROM vw_lixo_peter GROUP BY 1,2,3 ORDER BY 1,2,3;
   city   | has_street | has_num |    n    
----------+------------+---------+---------
 bogota   | t          | t       | 1718442
 medellin | t          | t       |  478098
```

## via_name profile
```
select * from vw2syntax_lixo_peter where syntaxtype='L#LL' LIMIT 3;
 street_name  | syntaxtype 
--------------+------------
 CL 52BBIS S  | L#LL
 CR 74A SUR   | L#LL
 CL 67ABISA S | L#LL

select syntaxtype, count(*) n from vw2syntax_lixo_peter group by 1 order by 2 desc, 1;
 syntaxtype  |  n   
-------------+------
 L#L         | 5760
 L#LL        | 2185
 L#          |  856
```

## housenumber profile
```
select * from vw3numsyntax_lixo_peter where syntaxtype='L#LL' LIMIT 3;
 housenumber | syntaxtype 
-------------+------------
 IN 18 CA B  | L#LL
 IN 17 CA A  | L#LL
 IN 6 CA B   | L#LL

select * from vw3numsyntax_lixo_peter where random()>0.99 AND syntaxtype='L#L' LIMIT 3;
 housenumber | syntaxtype 
-------------+------------
 IN 226B     | L#L
 IN 3 A      | L#L
 CA 1B       | L#L

select * from vw3numsyntax_lixo_peter where housenumber LIKE 'X%' LIMIT 3;
    housenumber     | syntaxtype 
--------------------+------------
 X CL 77A  LT 0059  | LL#LL#
 X CL 104C  LT 0128 | LL#LL#
 X CL 111  LT 0055  | LL#L#

select syntaxtype, count(*) n from vw3numsyntax_lixo_peter group by 1 order by 2 desc, 1; syntaxtype |   n   
------------+-------
 #L#        | 77842
 #L-#       | 65745
 #L#L       | 45363
 #L-#(#)    | 29660
 #-#(#)     | 26218
 #-#        | 24669
 ##         | 19271
 ##L        | 14373
 LL#LL#     |  7446
 LL#L#      |  6468
 #LL-#      |  3124
 L#         |  3117
 #L-#L      |  1854
 #LL-#(#)   |  1315
 #-#L       |   772
 LL#L#L#    |   364
 LL#LL#L#   |   293
 LL#LLL#    |   249
 LL#        |   212
 L#L#       |   194
 #LL-#(#)L  |   141
 L#L        |   130
```

----

## SQL
```sql
DROP VIEW vw_lixo_peter;
CREATE VIEW vw_lixo_peter AS
 SELECT 'medellin' as city, trim(a[1]) AS street_name, trim(a[2]) AS housenumber, geom FROM (SELECT regexp_split_to_array(address,'#') a, geom FROM lixo_peter_medellin) t1
 UNION ALL
 SELECT 'bogota',  trim(a[1]) AS street_name, trim(a[2]) AS housenumber, geom FROM (SELECT regexp_split_to_array(address,'#') a, geom FROM lixo_peter_bogota) t2
;
CREATE VIEW vw2syntax_lixo_peter AS
  SELECT DISTINCT street_name, syntaxtype
  FROM (
    SELECT *, translate( regexp_replace( regexp_replace(street_name,'[0-9]+','#','g'),  '[A-Za-z]+','L','g'), ' ', '') as syntaxtype
    FROM vw_lixo_peter
  ) t
;
CREATE VIEW vw3numsyntax_lixo_peter AS
  SELECT  DISTINCT housenumber, syntaxtype
  FROM (SELECT *, translate( regexp_replace( regexp_replace(housenumber,'[0-9]+','#','g'),  '[A-Za-z]+','L','g'), ' ', '') as syntaxtype FROM vw_lixo_peter) t
;
```

