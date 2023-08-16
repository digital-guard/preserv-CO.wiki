&nbsp; (atualização de [2022-09](https://github.com/digital-guard/preserv-CO/wiki/Grande-acervo-de-endere%C3%A7os-DANE-de-2022-09))

## Resumo das recomendações para o DANE
* gravar o arquivo em formato CSV padrão, ou seja, usando números decimais separados por ponto (notação internacional) e formatando o arquivo como UTF8 (ao invés de ISO-8859-1).
* inconsistência na coluna `clase`: supondo que um mesmmo ponto, com precisão 

## Perfil geral
Adoptamos el concepto de "punto y su incertidumbre", basado en el estándar [**Geo URI**](https://es.wikipedia.org/wiki/Esquema_geo_URI):
* **Latitud y longitud** determinadas por dos coordenadas de números reales, relativos ao [sistema de coordenadas geográficas](https://es.wikipedia.org/wiki/Coordenadas_geogr%C3%A1ficas) [WGS 84](https://en.wikipedia.org/wiki/World_Geodetic_System), es decir, la latitud y la longitud referenciadas por [EPSG:4326](https://epsg.io/4326).

* **Incertidumbre**: radio del círculo de validez alrededor de la ubicación. <br/>Se puede aproximar por la raíz cuadrada del área de la "región de validez". Por ejemplo, el rectángulo Geohash alrededor de su centroide.

Otros conceptos:

* Puntos de 

* " a "puntos de dirección 2D":

--------

## Metodologia e scripts

## Carga e inicialização
```
select avg(x) as avg,  stddev_pop(x) as dv, min(x) as mn, max(x) as mx from (select  sqrt(st_area( st_setsrid(ST_GeomFromGeoHash(geohash9),4326),true )) as x from mmdm12345_uniq) t ;

## Incerteza
```sql
select avg(x) as avg,  stddev_pop(x) as dv, min(x) as mn, max(x) as mx from (
  select  sqrt(st_area( st_setsrid(ST_GeomFromGeoHash(geohash9),4326),true )) as x
  from mmdm12345_uniq
) t ;
-- 4.745991272057564 | 0.012651143663679913 | 4.697787242803238 | 4.7612968375779054
```
