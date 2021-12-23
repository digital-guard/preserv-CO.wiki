Ver [OSM/Colombia Guide for mapping#Addresses](https://wiki.openstreetmap.org/wiki/Colombia/Guide_for_mapping#Addresses) para nomenclatura e detalhes. Na [issue 41](https://github.com/digital-guard/preserv/issues/41) estamos fixando método de controle.

A seguir os nomes de coluna *street_name* e *housenumber* são os convencionados pelo modelo de dados AddressForAll.

**Volumetria**:
```
SELECT city, street_name>'' as has_street, housenumber>'' as has_num, COUNT(*) n
FROM vw_lixo_peter GROUP BY 1,2,3 ORDER BY 1,2,3;

   city   | has_street | has_num |    n    
 ---------+------------+---------+---------
 bogota   | t          | t       | 1718442
 medellin | t          | t       |  478098
```
Abaixo em *syntaxtype* temos `L`=letra e `d`=dígito. Na verdade "um ou mais" dígitos e "um ou mais" letras, com sequência  interrompida por espaço ou outra pontuação.

<!-- Como o símbolo "#" foi removido de *address* na `vw_lixo_peter` (ver SQL no final desta página), o símbolo `#` nas análises de perfil a seguir não tem nada haver  (!) com o separador de nome de via da sintaxe de endereço colombiana. Nas  análises de perfil o símbolo `#` é indicador de um ou mais dígitos e `L` uma ou mais letras, interrompidos por espaço ou outra pontuação. PS: pode-se trocar `#` por `D` para indicar dígito com mais clareza. -->
 
## via_name profile
```
select * from vw2syntax_lixo_peter where syntaxtype='LdLL' LIMIT 3;
 street_name  | syntaxtype 
--------------+------------
 CL 52BBIS S  | LdLL
 CR 74A SUR   | LdLL
 CL 67ABISA S | LdLL

select syntaxtype, count(*) n from vw2syntax_lixo_peter group by 1 order by 2 desc, 1;
 syntaxtype  |  n   
-------------+------
 LdL         | 5760
 LdLL        | 2185
 Ld          |  856
```

## housenumber profile
```
select * from vw3numsyntax_lixo_peter where syntaxtype='LdLL' LIMIT 3;
 housenumber | syntaxtype 
-------------+------------
 IN 18 CA B  | LdLL
 IN 17 CA A  | LdLL
 IN 6 CA B   | LdLL

select * from vw3numsyntax_lixo_peter where random()>0.99 AND syntaxtype='LdL' LIMIT 3;
 housenumber | syntaxtype 
-------------+------------
 IN 226B     | LdL
 IN 3 A      | LdL
 CA 1B       | LdL

select * from vw3numsyntax_lixo_peter where housenumber LIKE 'X%' LIMIT 3;
    housenumber     | syntaxtype 
--------------------+------------
 X CL 77A  LT 0059  | LLdLLd
 X CL 104C  LT 0128 | LLdLLd
 X CL 111  LT 0055  | LLdLd


select syntaxtype, count(*) n from vw3numsyntax_lixo_peter group by 1 order by 2 desc, 1;

 syntaxtype |   n   
------------+-------
 dLd        | 77842
 dL-d       | 65745
 dLdL       | 45363
 dL-d(d)    | 29660
 d-d(d)     | 26218
 d-d        | 24669
 dd         | 19271
 ddL        | 14373
 LLdLLd     |  7446
 LLdLd      |  6468
 dLL-d      |  3124
 Ld         |  3117
 dL-dL      |  1854
 dLL-d(d)   |  1315
 d-dL       |   772
 LLdLdLd    |   364
 LLdLLdLd   |   293
 LLdLLLd    |   249
 LLd        |   212
 LdLd       |   194
 dLL-d(d)L  |   141
 LdL        |   130
 -d         |    96
 -dL        |    95
 dL         |    82
 d          |    60
 LL         |    46
 ...        |   ...

select housenumber from vw_lixo_peter where housenumber ~ '^[a-z]' LIMIT 3;  -- 69 rows
 housenumber 
-------------
 null
 null
 null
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
  SELECT DISTINCT street_name, translate(s,'#','d') AS syntaxtype
  FROM (
    SELECT *, translate( regexp_replace( regexp_replace(street_name,'[0-9]+','#','g'),  '[A-Za-z]+','L','g'), ' ', '') as s
    FROM vw_lixo_peter
  ) t
;
CREATE VIEW vw3numsyntax_lixo_peter AS
  SELECT  DISTINCT housenumber, translate(s,'#','d') AS syntaxtype 
  FROM (
    SELECT *, translate( regexp_replace( regexp_replace(housenumber,'[0-9]+','#','g'),  '[A-Za-z]+','L','g'), ' ', '') as s
    FROM vw_lixo_peter
  ) t
;
```

