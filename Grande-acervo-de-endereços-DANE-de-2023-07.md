&nbsp; (atualização de [2022-09](https://github.com/digital-guard/preserv-CO/wiki/Grande-acervo-de-endere%C3%A7os-DANE-de-2022-09))

## Resumo das recomendações para o DANE
* gravar o arquivo em formato CSV padrão, ou seja, usando números decimais separados por ponto (notação internacional) e formatando o arquivo como UTF8 (ao invés de ISO-8859-1).
* inconsistência na coluna `clase`: supondo que um mesmmo ponto, com precisão 
* ...

## Terminología 
Adoptamos el concepto de "punto y su incertidumbre", basado en el estándar [**Geo URI**](https://es.wikipedia.org/wiki/Esquema_geo_URI):
* **Latitud y longitud** determinadas por dos coordenadas de números reales, relativos ao [sistema de coordenadas geográficas](https://es.wikipedia.org/wiki/Coordenadas_geogr%C3%A1ficas) [WGS 84](https://en.wikipedia.org/wiki/World_Geodetic_System), es decir, la latitud y la longitud referenciadas por [EPSG:4326](https://epsg.io/4326).

* **Incertidumbre**: radio del círculo de validez alrededor de la ubicación. <br/>Se puede aproximar por la raíz cuadrada del área de la "región de validez". Por ejemplo, el rectángulo Geohash alrededor de su centroide.

Otros conceptos:

* **Archivo del MND**: Marco Nacional de Direcciones, conforme [geoportal.dane.gov.co/servicios/descarga-y-metadatos](https://geoportal.dane.gov.co/servicios/descarga-y-metadatos/datos-geoestadisticos/?cod=101); o el archivo más reciente proporcionado por e-mail. Em geral arquivo [formato CSV](https://en.wikipedia.org/wiki/Comma-separated_values) (idealmente [UTF-8](https://en.wikipedia.org/wiki/UTF-8#Adoption) con encabezado y separado por comas).<br/>PS: última actualización en julio de 2023.

*  **Hogar** del MND: conforme [DANE](https://geoportal.dane.gov.co/servicios/atlas-estadistico/src/Tomo_II_Social/2.1.-tama%C3%B1o-del-hogar.html); y su equivalente en inglés, *domicile*, conforme [Wikipedia](https://en.wikipedia.org/wiki/Domicile_(law)).

*  **Punto de hogar** del MND: punto del *Archivo del MND*, interpretado como punto Geo URI sin altitud y sin incertidumbre.

* **Punto de dirección 2D** del MND: punto geográfico bidimensional con las siguientes características,
   * interpretado como **punto Geo URI** sin altitud y **con incertidumbre** de \~2 m;
   * representa **uno o más hogares**.

## Perfil geral (resumen ejecutivo)

...
y el concepto de "dirección": @~Sayda Morera  nos envió por e-mail el archivo CSV actualizado, con fecha de julio de 2023, con 28753626 hogares.
Nuestra evaluación es que estos "puntos de hogar" se pueden reducir a 15475342 puntos de dirección 2D.

--------

## Metodologia e scripts
Para chegamos nas conclusões do relatório 
## Carga e inicialização
```sql
COPY co_marco202307_ok FROM 'file.csv' CSV HEADER; -- file corrected for UTF8

DROP TABLE mmdm12345_uniq CASCADE;
CREATE TABLE mmdm12345_uniq AS
  SELECT *, regexp_split_to_array(trim(address,chr(160)||' '||chr(13)||chr(10)),'\s+') as w
  FROM (
   select  geohash9, dpto_mpio, max(direccion_normalizada) AS address,
           min(direccion_normalizada) AS address_min,
           min(clase) as clase_mn, max(clase) as clase_mx,
           count(*) n
   from  (
    SELECT *,
       st_geohash( ST_SetSRID(ST_MakePoint( lon::float, lat::float) , 4326), 9) as geohash9
    FROM co_marco202307_ok -- 28753626 rows
   ) t1
   GROUP BY 1,2
   ORDER BY 1,2
 ) t2; -- 15475342 rows
```
## Snap to grid

La siguiente ilustración muestra el concepto de incertidumbre estandarizado por Geo URI, y cómo este concepto surge de la transformación "snap to grid" (ajustar a la grilla), cuando imponemos una grilla discreta en los puntos originales.

![image](https://github.com/digital-guard/preserv-CO/assets/1651447/8a33a53b-6bb5-44df-9860-7f2440823530)

Debido a que es fácil de implementar, adoptamos la grilla Geohash. <br/>PS: porque cada punto tiene una etiqueta estandarizada (el geocódigo Geohash), simplifica los informes de puntos, que ahora tienen una representación más sucinta y legible por humanos.

## Incerteza e historgramas de localização
```sql
select avg(x) as avg,  stddev_pop(x) as dv, min(x) as mn, max(x) as mx from (
  select  sqrt(st_area( st_setsrid(ST_GeomFromGeoHash(geohash9),4326),true )) as x
  from mmdm12345_uniq
) t ;
-- 4.745991272057564 | 0.012651143663679913 | 4.697787242803238 | 4.7612968375779054

select n as n_hogar, count(*) n_2d, round( (100.0*count(*)::float/15475342.0)::numeric,1)::text||'%' as n_2d_perc
from mmdm12345_uniq group by 1 order by 1;
```

clase | n_hogar |  n_2d   | n_2d_perc 
----------|---------|---------|-----------
1 |       1 | 7362287 | 47.6%
1 |       2 | 3490619 | 22.6%
1 |       3 |  713744 | 4.6%
1 |       4 |  284328 | 1.8%
1 |       5 |  102270 | 0.7%
1 |       6 |   59243 | 0.4%
1 |       7 |   28891 | 0.2%
1 |       8 |   22070 | 0.1%
1 |       9 |   11923 | 0.1%
1 |      10 |   11049 | 0.1%
1 |      11 |    6367 | 0.0%
1 |      12 |    6339 | 0.0%
1 |      13 |    3865 | 0.0%
1 |      14 |    3936 | 0.0%
1|...|...|...
1|3239 |       1 | 0.0%
1|3543 |       1 | 0.0%
1|3835 |       1 | 0.0%
...|...|...|...
2 |       1 |  672151 | 4.3%
2 |       2 |  302207 | 2.0%
2 |       3 |   18122 | 0.1%
2 |       4 |   10644 | 0.1%
2 |       5 |    1563 | 0.0%
2 |       6 |    1633 | 0.0%
2 |       7 |     513 | 0.0%
2 |       8 |     737 | 0.0%
2 |       9 |     270 | 0.0%
2 |      10 |     421 | 0.0%
2 |      11 |     201 | 0.0%
2 |      12 |     318 | 0.0%
2 |      13 |     152 | 0.0%
2 |      14 |     231 | 0.0%
2 |      15 |     102 | 0.0%
2 |      16 |     208 | 0.0%
2 |      17 |      59 | 0.0%
...|...|...|...
3 |       1 | 1386546 | 9.0%
3 |       2 |  892583 | 5.8%
3 |       3 |   10207 | 0.1%
3 |       4 |    7527 | 0.0%
3 |       5 |    1025 | 0.0%
3 |       6 |    1050 | 0.0%
3 |       7 |     434 | 0.0%
3 |       8 |     489 | 0.0%
3 |       9 |     245 | 0.0%
3 |      10 |     276 | 0.0%
3 |      11 |     142 | 0.0%
3 |      12 |     188 | 0.0%
3 |      13 |     128 | 0.0%
3 |      14 |     162 | 0.0%

## Scripts

```sql
CREATE TABLE mmdm12345_uniq_good AS

SELECT geohash9, dpto_mpio, n, address,

CASE

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: CL 16A 36 88 LC 36 MZ 1D
THEN w[1] || ' ' || w[2]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
THEN w[1] || ' ' || w[2] || ' ' || w[3]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^ *$'            and w[7] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 58 N 5B N  75 BQ 7 AP 303
THEN w[1] || ' ' || w[2] || ' ' || w[3]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: KR 1 N 17 92
THEN w[1] || ' ' || w[2] || ' ' || w[3]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^([A-Z])|(BIS)$'       and w[5] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
THEN w[1] || ' ' || w[2]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]$'               and w[5] ~ '^BIS$'           and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 42D 17 E BIS 46 LC 14 MZ 9
THEN w[1] || ' ' || w[2]

ELSE NULL

END AS via_name,

CASE

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: CL 16A 36 88 LC 36 MZ 1D
THEN w[3] || ' ' || w[4]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
THEN w[4] || ' ' || w[5] || ' ' || w[6]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^ *$'            and w[7] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 58 N 5B N  75 BQ 7 AP 303
THEN w[4] || ' ' || w[5] || ' ' || w[7]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: KR 1 N 17 92
THEN w[4] || ' ' || w[5]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^([A-Z])|(BIS)$'       and w[5] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
THEN w[3] || ' ' || w[4] || ' ' || w[5]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]$'              and w[5] ~ '^BIS$'            and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 42D 17 E BIS 46 LC 14 MZ 9
THEN w[3] || ' ' || w[4] || ' ' || w[5] || ' ' || w[6]

ELSE NULL

END AS house_number

FROM mmdm12345_uniq

WHERE clase_mn=1 AND
(
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$') OR                                                          -- exemplo: CL 16A 36 88 LC 36 MZ 1D
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$' and w[6] ~ '^[0-9]+[A-Z]*$') OR -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$' and w[6] ~ '^ *$' and w[7] ~ '^[0-9]+[A-Z]*$') OR -- exemplo: CL 58 N 5B N  75 BQ 7 AP 303
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^[A-Z]*[0-9]+[A-Z]*$') OR                        -- exemplo: KR 1 N 17 92
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^([A-Z])|(BIS)$'      and w[5] ~ '^[0-9]+[A-Z]*$') OR                              -- exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]$'              and w[5] ~ '^BIS$'           and w[6] ~ '^[0-9]+[A-Z]*$')    -- exemplo: CL 42D 17 E BIS 46 LC 14 MZ 9
)
; -- 10529309 rows

-----
DROP TABLE mmdm12345_uniq_bad1 CASCADE;
CREATE TABLE mmdm12345_uniq_bad1 AS
SELECT dpto_mpio, via_name, house_number, n_dup, unnest(ghs) as ghs8 
FROM (
 select dpto_mpio, via_name, house_number, count(*) n_dup, array_agg(distinct substring(geohash9,1,8)) as ghs
 from mmdm12345_uniq_good
 group by 1,2,3 having count(*)>1
) t -- 827275 (8% de 10529309) registros representando o mesmo endereço horizontal (sem complemento).
WHERE cardinality(ghs)>1
ORDER BY 1,2,3, 5
; -- 1997814 rows (pontos suficientemente distantes porém envolvidos em duplicação de endereço horizontal)

CREATE VIEW mmdm12345_uniq_bad2 AS
SELECT geohash9, dpto_mpio, via_name, house_number, complete_address, n_dup, n_originais, ST_Y(geom) as lat, ST_X(geom) as lon
FROM (
  SELECT g.geohash9, g.dpto_mpio, g.via_name, g.house_number, g.complete_address, b.n_dup,
       g.n as n_originais, ST_PointFromGeoHash(g.geohash9) as geom                                                    
  FROM mmdm12345_uniq_good g INNER JOIN mmdm12345_uniq_bad1 b
  ON g.dpto_mpio=b.dpto_mpio AND g.via_name=b.via_name
     AND g.house_number=b.house_number
     AND substring(g.geohash9,1,8)=b.ghs8
) t
ORDER BY 2,3,4
; -- 2736565 rows (maior que 1997814 pois explode ghs8)
  -- = 26% de 10529309. Restam 10529309-2736565 = 7792744 goods. 
```

