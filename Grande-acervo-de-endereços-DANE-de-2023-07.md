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

n_hogar |  n_2d   | n_2d_perc 
---------|---------|-----------
1 | 9420984 | 60.9%
2 | 4685409 | 30.3%
3 |  742073 | 4.8%
4 |  302499 | 2.0%
5 |  104858 | 0.7%
6 |   61926 | 0.4%
7 |   29838 | 0.2%
8 |   23296 | 0.2%
9 |   12438 | 0.1%
10 |   11746 | 0.1%
11 |    6710 | 0.0%
12 |    6845 | 0.0%
13 |    4145 | 0.0%
14 |    4329 | 0.0%
15 |    2953 | 0.0%
16 |    3746 | 0.0%
17 |    2201 | 0.0%
18 |    2639 | 0.0%
19 |    1808 | 0.0%
20 |    3264 | 0.0%
21 |    1662 | 0.0%
22 |    1598 | 0.0%
23 |    1124 | 0.0%
24 |    1629 | 0.0%
25 |    1094 | 0.0%
26 |    1206 | 0.0%
27 |     843 | 0.0%
28 |    1083 | 0.0%
29 |     767 | 0.0%
...|...|...
3239 |       1 | 0.0%
3543 |       1 | 0.0%
3835 |       1 | 0.0%

