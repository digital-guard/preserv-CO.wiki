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

