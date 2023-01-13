Dados trazidos de https://geoportal.dane.gov.co/servicios/descarga-y-metadatos/datos-geoestadisticos/?cod=101

```sql
-- Duplicações com pontos iguais ou a menos de 5 metros:
select count(*) n_pontos, sum(n) as n_enderecos FROM (
  select  st_geohash( ST_SetSRID(ST_MakePoint( replace(longitud,',','.')::float, replace(latitud,',','.')::float) , 4326), 9) as geohash,
          count(*) n  
  from mmdm12345  group by 1 having count(*)>1
) t;  -- 2613453 | 10524506 = 46%!

--   from mmdm12345  group by 1 having count(*)>2
--   7037062 = 31%

--------------

CREATE TABLE mmdm12345_uniq AS
  SELECT *, regexp_split_to_array(address,' ') as w
  FROM (
   select  geohash9, dpto_mpio, (array_agg(direccion_normalizada))[1] AS address 
   from  (
    SELECT *,
       st_geohash( ST_SetSRID(ST_MakePoint( replace(longitud,',','.')::float, replace(latitud,',','.')::float) , 4326), 9) as geohash9
    FROM mmdm12345
   ) t1
   GROUP BY 1,2
   ORDER BY 1,2
 ) t2
; -- 14912055
----

select sum(n) as n_tot FROM (
  select w[1] w1, w[2] w2, count(*) n from mmdm12345_uniq group by w[1], w[2] having COUNT(*)>1 ORDER BY 3 DESC, w[1], w[2]
) t; -- 14595958 = 97.9%
-- com duplicação seria 22468733 = 98.5%
 
select sum(n) as n_tot FROM (
  select w[1] w1, w[2] w2, count(*) n from mmdm12345_uniq group by w[1], w[2] having COUNT(*)>2 ORDER BY 3 DESC, w[1], w[2]
) t; -- 14496758 = 97.2%
-- com duplicação seria 22355995 = 98.0%
-------------

select sum(n) as n_tot FROM (
  select dpto_mpio, w[1] w1, w[2] w2, count(*) n
  from mmdm12345_uniq  where w[2] ~ '^[0-9]'
  group by 1, w[1], w[2] having COUNT(*)>2
) t; -- 12143243 = 81%

select sum(n) as n_tot FROM (
  select dpto_mpio, regexp_replace(address,'[0-9].+$',''), count(*) n
  from mmdm12345_uniq  where w[2] ~ '^[A-Z]'
  group by 1,2 having COUNT(*)>2
) t; -- 517775 = 3.5%

-- apenas 390 casos com where w[2] ~ '^[^A-Z0-9]'

-------
CREATE TABLE mmdm12345_uniq_name AS
  select 1 as tipo, geohash9,dpto_mpio, w[1] || ' '|| w[2] via_name, array_to_string(w[3:],' ') as house_number
  from mmdm12345_uniq  where w[2] ~ '^[0-9]'
  UNION ALL
  (select 2, geohash9,dpto_mpio, regexp_replace(address,'[0-9].+$',''), regexp_replace(address,'^[^0-9]+','')
  from mmdm12345_uniq  where w[2] ~ '^[A-Z]'
  )
  ORDER BY 2
; -- 14719970

CREATE TABLE mmdm12345_uniq_name AS
  select geohash9,dpto_mpio, 
  CASE 
     WHEN w[2] ~ '^[0-9]' AND w[3] ~ '^[A-Z]$' THEN concat(w[1],' ',w[2],' ',w[3]) -- ex. KR 1 N 
     WHEN w[2] ~ '^[0-9]' THEN w[1] ||' '|| w[2]
     ELSE regexp_replace(address,'[0-9].+$','')
  END AS via_name,
  CASE 
     WHEN w[2] ~ '^[0-9]' AND w[3] ~ '^[A-Z]$' THEN  array_to_string(w[4:],' ') 
     WHEN w[2] ~ '^[0-9]' THEN array_to_string(w[3:],' ')
     ELSE regexp_replace(address,'^[^0-9]+','')
  END as house_number
  FROM mmdm12345_uniq
; -- 14719970
```

-----

RASCUNHO 

Como identificar via_name e house_number em direccion_normalizada?

Ao que parece a estrutura geral é: `via principal +  via generadora + numero de placa + complementos`.

Como obter

    via_name = via principal +  via generadora
    house_number = numero de placa

a partir de direccion_normalizada?


O campo direccion_normalizada usa espaço para separar as informações, fazendo um split com

```sql
select dir_size, count(*) as qtd_enderecos
from
(
     select array_length(regexp_split_to_array(direccion_normalizada, '
'),1) as dir_size
     from mmdm12345
) d
group by dir_size
order by 1
```

obtemos a contagem de endereços por quantidade de informações separadas
por espaço em direccion_normalizada:

dir_size |  qtd_enderecos
----|---------
   1 |  197146
   2 |  750210
   3 |  591903
   4 | 7401724
   5 | 3436565
   6 | 4261642
   7 | 1452587
   8 | 2514500
   9 | 1044283
  10 |  557741
  11 |  323755
  12 |  162562
  13 |   63917
  14 |   27952
  15 |   13698
  16 |    8098
  17 |    4949
  18 |    2936
  19 |    1914
  20 |    1795
  21 |     580
  22 |     587
  23 |     138
  24 |     303
  25 |      44
  26 |      49
  27 |      60
  28 |      49
  29 |      12
  30 |      29
  31 |      20
  32 |      17
  33 |       8
  34 |       5
  35 |       5
  36 |       5
  37 |      14
  38 |       2
  39 |       3
  40 |       4
  41 |       2
  42 |       3
  45 |       1
  46 |       1
     |    1123


Pelos resultados acima, cerca de 90% possuem mais de 4 informações em direccion_normalizada.


O sql a seguir exibe alguns exemplos de direccion_normalizada:

```sql
with a AS (
select direccion_normalizada,
array_length(regexp_split_to_array(direccion_normalizada, ' '),1) as
dir_size
from mmdm12345
)
SELECT *
FROM
(
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 1
     limit 5
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 2
     limit 5
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 3
     limit 5
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 4
     limit 5
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 5
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 6
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 7
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 8
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 9
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 10
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 11
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 12
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 13
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 14
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 15
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 16
     limit 10
     )
     union
     (
     SELECT dir_size, direccion_normalizada FROM a where dir_size= 17
     limit 10
     )
) x
ORDER BY 1,2
;
```

dir_size |                           direccion_normalizada
--------|----------------------------------------------------------------------------
1 | B
         1 | PERALONSO
         1 | PORTUGAL
         1 | SANTANA
         1 | SORRENTO
         2 | CAMPO ALEGRE
         2 | EL CAIRO
         2 | LA CAROLINA
         2 | LA DELFINA
         2 | LOS GUAYABALES
         3 | ARANJUEZ LT 4
         3 | CARTAGENA LAS CORDOBAS
         3 | CL 9K 6S
         3 | EL MOLINO A
         3 | RANCHO SAN NICOLAS
         4 | CL 30 80 40
         4 | CL 4 7 42
         4 | CL 4 7 56
         4 | CL 42 80 05
         4 | KR 39 29 38
         5 | CL 18 3 10
         5 | CL 18 BIS 52 A
         5 | CL 2C O 80 01
         5 | CL 3C O 94A 72
         5 | KR 1 N 17 28
         5 | KR 1 N 17 42
         5 | KR 1 N 17 60
         5 | KR 1 N 17 72
         5 | KR 1 N 17 86
         5 | KR 3 BIS 62A 04
         6 | CL 11 2 57 AP 402
         6 | CL 11 2 57 AP 502
         6 | KR 1 N 17 92
         6 | KR 28M 2 34 A 57
         6 | KR 3 10 80 AP 202
         6 | KR 3 10 80 AP 203
         6 | KR 3 10 80 PQ 4
         6 | KR 3 10 80 PQ 7
         6 | KR 5 16 129 LC 101
         6 | KR 6 16 59 AP 202
         7 | CL 11 2 57 AP ESTUDIO 702
         7 | CL 12 120B O 002296 LT 0030
         7 | KR 121A 12B O 002296 LT 0032
         7 | KR 1A N T 1 E 03
         7 | KR 2 N 17 35 AP 201
         7 | KR 3 2 25 PU DE POLICIA
         7 | KR 3 4 S O  03
         7 | KR 7C 1AC 1 BR LC 4
         7 | KR 94C 0B O 001815 LT 0000
         7 | LC 26 PARCELACION ALTOS DE LAS MAN
         8 | CL 16A 36 28 LC 26 MZ 1D
         8 | CL 16A 36 34 LC 27 MZ 1D
         8 | CL 16A 36 46 LC 29 MZ 1D
         8 | CL 16A 36 52 LC 30 MZ 1D
         8 | CL 16A 36 64 LC 32 MZ 1D
         8 | CL 16A 36 70 LC 33 MZ 1D
         8 | CL 16A 36 88 LC 36 MZ 1D
         8 | DG 1BT 1 08 LC 90 MZ C
         8 | DG 1BT 1 12 LT 92 MZ C
         8 | KR 10 4 15 CA 3 MZ 2
         9 | CL 7 1A S 13 LC 7 MZ A
         9 | CL 7 1A S 25 LC 5 MZ A
         9 | CL 7 1A S 51 LC 1 MZ A
         9 | CL 7A 1A S 44 LC 11 MZ A
         9 | CL 7A 1A S 52 LC 10 MZ A
         9 | CL 7B 1A S 03 E LC 67 MZ
         9 | CL 7B 1A S 19 E LC 64 MZ
         9 | CL 8 1A S 14 E LC 70 MZ
         9 | CL 8 1A S 32 E LC 73 MZ
         9 | DG 1AT 1 15 LC 92 BR MZ C
        10 | CGTO PANCE VDA LA VORAGINE RINCON DE CHORO DE PLATA
        10 | CL 16 O 3 N 07 LC 3 ET II
        10 | CL 48 BIS 92 101 CL 48 BIS 92 101
        10 | CL 8 N 5 N  18 20 LC 4
        10 | KR 11 E 23 41 AP 101A 20 HC VE
        10 | KR 11 E 24 41 A HC VERD AP 101
        10 | KR 13A 15B 28 LC 5 SECT 5 MZ 27
        10 | KR 14 15C 04 LC 8 SECT 5 MZ 47
        10 | KR 18B 18 54 LC 9 LA ESTANCIA MZ 2
        10 | KR 38C 1 13 BIS 08 LC 5 MZ B
        11 | CL 13B N 10 N  37 LC 6 MZ 34
        11 | CL 15 N 15 N  18 LC 19 MZ 5
        11 | CL 15 N 15 N  30 LC 21 MZ 5
        11 | CL 15 N 15 N  36 LC 22 MZ 5
        11 | CL 15 N 15 N  48 LC 24 MZ 5
        11 | CL 15 N 15 N  66 LC 27 MZ 5
        11 | CL 24 O 1 N 55 LC 61 LA TRINIDAD I
        11 | CL 33 44 36 P1 34 P2 LC 24 MZ 11
        11 | KR 28 E 12 E  06 AP E2 1 02
        11 | KR 9 9 05 BALCONES DE V CA 189 MZ G
        12 | CL 1 BIS N O 1  47 LC 15 MZ D
        12 | CL 22A 35 S 59 ET 2 2 BQ 21 AP 304
        12 | CL 22A 35 S 59 ET 2 2 BQ 21 AP 402
        12 | CL 22A 35 S 60 ET 2 2 BQ 24 AP 103
        12 | CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
        12 | CL 22A 36 S 33 ET 2 2 BQ 18 AP 103
        12 | CL 22A 36 S 33 ET 2 2 BQ 18 AP 201
        12 | CL 4 173 280 PARCELACION LOMA DEL VIENTO ET I 4 T
        12 | CL 4 173 280 PARCELACION LOMA DEL VIENTO ET II 29 T
        12 | CL 4 173 280 PARCELACION LOMA DEL VIENTO ET II 48 T
        13 | CGTO LA BUITRERA VDA LA BUITRERA L 11 PARCELACION LA RIVERITA MZ F
        13 | CL 16 50 S 17 ET 1 SECT A 10 LC MZ A
        13 | CL 20B 41 E S  10 LC 16 SECT D MZ 10
        13 | CL 20B 49 E S  06 34 LC 1 1 MZ C
        13 | KR 41 E S 20  28 LC 8 SECT D MZ 10
        13 | KR 41 E S 20B  54 LC 14 SECT D MZ 19
        13 | KR 51A S 20 E 11 SECT J 3 BQ 3 AP 504
        13 | KR 51A S 20 E 27 SECT J 3 BQ 2 AP 102
        13 | KR 51A S 20 E 27 SECT J 3 BQ 2 AP 502
        13 | KR 51A S 20 E 43 SECT J 3 BQ 1 AP 103
        14 | CGTO EL HORMIGUERO VDA VALLE DEL LILI HC EL CAPRICHO PARCEL CAPRICHO L2
        14 | CGTO EL HORMIGUERO VDA VALLE DEL LILI HC EL CAPRICHO PARCEL CAPRICHO L6
        14 | CGTO LA BUITRERA VDA LA BUITRERA K 113 BIS 5 80 CA D 29
        14 | CGTO PANCE VDA LA VIGA 127 9 100 CD PARAISO DEL RIO CA 10
        14 | CGTO PANCE VDA LA VIGA 127 9 100 CD PARAISO DEL RIO CA 12
        14 | CGTO PANCE VDA LA VIGA 127 9 100 CD PARAISO DEL RIO CA 2
        14 | CGTO PANCE VDA LA VIGA 127 9 100 CD PARAISO DEL RIO CA 4
        14 | CGTO PANCE VDA LA VIGA 127 9 100 CD PARAISO DEL RIO CA 8
        14 | CGTO PANCE VDA LA VIGA 18 152 160 PARCELACION GUADUALES DELRIO CA 19
        14 | KR 44B S 20B S  20B 28 27 LC 3 2 MZ D
        15 | CGTO EL HORMIGUERO VDA VALLE D LILI CL 47 117 55 LA ALDABA 8 G
        15 | CGTO EL HORMIGUERO VDA VALLE DEL LILI CL 47 117 55 LAALDABA GJ 2
        15 | CGTO EL HORMIGUERO VDA VALLE DEL LILI L N 3 SAN GABRIEL ANDALUCIA MZ D
        15 | CGTO PANCE VDA LA VIGA 144 5C 190 C R SOLARES DE PANCE CA 1
        15 | CL 18B 41 E S  06 19 LC 1 ET I SE MZ F
        15 | CL 18B 41 E S  14 19 LC 3 ET I SE MZ F
        15 | CL 18B 41 E S  22 19 LC 5 ET I SE MZ F
        15 | KR 41 E S 18B  24 8 LC 22 ET I SE MZ F
        15 | KR 41 E S 18B  28 8 LC 23 ET I SE MZ F
        15 | KR 41 E S 18B  44 8 LC 26 ET I SE MZ F

A contagem a seguir :

```sql
select count(*) --direccion_normalizada d, w, w[2] w2, w[3] w3
from
(
     select
direccion_normalizada,regexp_split_to_array(direccion_normalizada, ' ') as w
     from mmdm12345
) t
where

     (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[0-9]*[A-Z]*$'  and w[3] ~
'^[0-9]*[A-Z]*$') OR -- exemplo: CL 16A 36 88 LC 36 MZ 1D
     (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[0-9]*[A-Z]*$'  and w[3] ~ '^[A-Z]$' and w[4] ~ '^[0-9]*[A-Z]*$') OR -- exemplo: KR 1 N 17 92
     (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[0-9]*[A-Z]*$'  and w[3] ~'^[A-Z]$' and w[4] ~ '^[0-9]*[A-Z]*$' and w[5] ~ '^[A-Z]$') OR -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
     (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[0-9]*[A-Z]*$'  and w[3] ~'^[0-9]*[A-Z]*$' and w[4] ~ '^[A-Z]$') --exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
;  --   20798860 endereços
```

As regex contidas no sql acima capturam via principal + via generadora?
Caso afirmativo, a próxima posição no array w conteria o número? As
demais posições poderiam ser tratadas como um complemento?

Seriam esses exemplos de separação direccion_normalizada em via_name e house_number:

CL 16A 36 88 LC 36 MZ 1D
via_name=CL 16A 36
house_number=88
complemento=LC 36 MZ 1D


KR 1 N 17 92
via_name=KR 1 N 17
house_number=92


CL 15 N 15 N  18 LC 19 MZ 5
via_name=CL 15 N 15 N
house_number=18 (notar que foi ignorada a posição do array com espaço vazio)
complemento=LC 19 MZ 5

CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
via_name=CL 22A 36 S
house_number=18
complemento=ET 2 2 BQ 26 AP 102

?







## Obter via_name e house_number

Dados foram ingestados na base `ingest99` conforme https://github.com/digital-guard/preserv-CO/tree/main/data/_pk0006.02.


Total ingestado:

```sql
ingest99=# SELECT count(file_id) FROM ingest.feature_asis;
  count
----------
 14911516
(1 row)
```

_View_ criada para avaliar a forma de obter `via_name` e `house_number` a partir do atributo `properties->>'address'`:

```sql
CREATE or replace VIEW endereco_com_via_num AS
SELECT properties->>'address',

CASE
WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: CL 16A 36 88 LC 36 MZ 1D
THEN w[1] || ' ' || w[2] || ' ' || w[3]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
THEN w[1] || ' ' || w[2] || ' ' || w[3] || ' ' || w[4] || ' ' || w[5]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^ *$'            and w[7] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 58 N 5B N  75 BQ 7 AP 303
THEN w[1] || ' ' || w[2] || ' ' || w[3] || ' ' || w[4] || ' ' || w[5]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: KR 1 N 17 92
THEN w[1] || ' ' || w[2] || ' ' || w[3]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^([A-Z])|(BIS)$'       and w[5] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
THEN w[1] || ' ' || w[2] || ' ' || w[3] || ' ' || w[4]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]$'               and w[5] ~ '^BIS$'           and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 58 N 5B N  75 BQ 7 AP 303
THEN w[1] || ' ' || w[2] || ' ' || w[3] || ' ' || w[4] || ' ' || w[5]
END AS via_name,

CASE
WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: CL 16A 36 88 LC 36 MZ 1D
THEN w[4]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
THEN w[6]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$'  and w[6] ~ '^ *$'            and w[7] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
THEN w[7]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$')
    -- exemplo: KR 1 N 17 92
THEN w[4]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^([A-Z])|(BIS)$'       and w[5] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
THEN w[5]

WHEN (w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]$'              and w[5] ~ '^BIS$'            and w[6] ~ '^[0-9]+[A-Z]*$')
    -- exemplo: CL 42D 17 E BIS 46 LC 14 MZ 9
THEN w[6]
END AS house_number

-- SELECT properties->>'address'
-- SELECT count(*)
FROM
(
    SELECT *, regexp_split_to_array(properties->>'address', ' ') as w
    FROM ingest.feature_asis
) t

WHERE
(
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$') OR                                                          -- exemplo: CL 16A 36 88 LC 36 MZ 1D
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$' and w[6] ~ '^[0-9]+[A-Z]*$') OR -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$' and w[6] ~ '^ *$' and w[7] ~ '^[0-9]+[A-Z]*$') OR -- exemplo: CL 58 N 5B N  75 BQ 7 AP 303
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$') OR                                                          -- exemplo: KR 1 N 17 92
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^([A-Z])|(BIS)$'       and w[5] ~ '^[0-9]+[A-Z]*$') OR                        -- exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]$'              and w[5] ~ '^BIS$'           and w[6] ~ '^[0-9]+[A-Z]*$')    -- exemplo: CL 42D 17 E BIS 46 LC 14 MZ 9
)
;
```

Contagem de dados que **satisfazem** as _regex_ utilizadas acima:

```sql
ingest99=# SELECT count(*)
FROM endereco_com_via_num
;
  count
----------
 11454652
(1 row)
```

Isso significa que **76,8%** dos dados ingestados satisfazem as _regex_.

Exemplos de dados que satisfazem:
```sql
ingest99=# SELECT *       
FROM endereco_com_via_num
LIMIT 20  
;
             ?column?              |   via_name    | house_number 
-----------------------------------+---------------+--------------
 CL 008 059 CA 003A                | CL 008 059 CA | 003A
 KR 33 119 31 AP 202               | KR 33 119     | 31
 KR 56 140 CA 10 MZ H              | KR 56 140 CA  | 10
 CL 148A 38 04 PI 2                | CL 148A 38    | 04
 DG 36 34 156 TO 2 AP 1102         | DG 36 34      | 156
 CL 19 11 134                      | CL 19 11      | 134
 KR 41A 148A 10 PI 2               | KR 41A 148A   | 10
 KR 9 E 28 32 PI 1                 | KR 9 E        | 28
 KR 6 42 19 LC 1                   | KR 6 42       | 19
 KR 52 102B 10                     | KR 52 102B    | 10
 KR 12 200 105 T2 02 FIRENZE AP 15 | KR 12 200     | 105
 CL 198 33 136                     | CL 198 33     | 136
 KR 43 105A 32                     | KR 43 105A    | 32
 CL 147 58A 66 M11 C2              | CL 147 58A    | 66
 AV 60 140 19 LC                   | AV 60 140     | 19
 CL 22 12 43 AP 1                  | CL 22 12      | 43
 CA 18B MZ 7                       | CA 18B MZ     | 7
 KR 51 124 67                      | KR 51 124     | 67
 KR 21 35 264 CA 50                | KR 21 35      | 264
 CL 147 25 30 T3 AP 101            | CL 147 25     | 30
(20 rows)


```


_View_ criada para avaliar `properties->>'address'` de dados que **não satisfazem** as _regex_ utilizadas na _view_ `endereco_com_via_num`:

```sql
CREATE or replace VIEW endereco_sem_via_num AS
SELECT properties->>'address'
FROM
(
    SELECT *, regexp_split_to_array(properties->>'address', ' ') as w
    FROM ingest.feature_asis
) t

WHERE
NOT(
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$') OR                                                          -- exemplo: CL 16A 36 88 LC 36 MZ 1D
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$' and w[6] ~ '^[0-9]+[A-Z]*$') OR -- exemplo: CL 15 N 15 N  18 LC 19 MZ 5
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[5] ~ '^([A-Z])|(BIS)$' and w[6] ~ '^ *$' and w[7] ~ '^[0-9]+[A-Z]*$') OR -- exemplo: CL 58 N 5B N  75 BQ 7 AP 303
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^([A-Z])|(BIS)$'      and w[4] ~ '^[A-Z]*[0-9]+[A-Z]*$') OR                                                          -- exemplo: KR 1 N 17 92
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^([A-Z])|(BIS)$'      and w[5] ~ '^[A-Z]*[0-9]+[A-Z]*$') OR                        -- exemplo: CL 22A 36 S 18 ET 2 2 BQ 26 AP 102
(w[1] ~ '^[A-Z]{2}$' and w[2] ~ '^[A-Z]*[0-9]+[A-Z]*$'  and w[3] ~ '^[A-Z]*[0-9]+[A-Z]*$' and w[4] ~ '^[A-Z]$'              and w[5] ~ '^BIS$'           and w[6] ~ '^[0-9]+[A-Z]*$')    -- exemplo: CL 42D 17 E BIS 46 LC 14 MZ 9
)
;
```

Para procurar padrões usar a consulta a _view_:

```sql
SELECT *
FROM endereco_sem_via_num
LIMIT 10000
;
```

Exemplos de dados que **não** satisfazem:
```sql
ingest99=# SELECT *
FROM endereco_sem_via_num
LIMIT 20
;
        ?column?        
------------------------
 PARAMO ALTO LC 2
 LA FLORINDA
 RODAMONTE
 OJO DE AGUA
 FATIMA
 CAPRICORNIO
 VENTICAS
 LOS CATATUMBOS
 LA LOMITA
 EL EUCALIPTUS
 LA MESA
 EL PROGRESO EL CASCAL
 MONTE ALEGRE
 LA PENITA
 LAS MESTIZAS 1
 EL PALOMAR DEL REFUGIO
 EL RANCHO
 LC VENTICAS
 SAN ROQUE
 EL ARROYO
(20 rows)

```