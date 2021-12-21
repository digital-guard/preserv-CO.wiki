```
DROP FOREIGN TABLE IF EXISTS med ;
DROP FOREIGN TABLE IF EXISTS bg0 ;
DROP FOREIGN TABLE IF EXISTS bg1 ;
DROP FOREIGN TABLE IF EXISTS bg2 ;

SELECT * FROM ingest.fdw_generate_direct_csv('/home/claiton/A4O_Datasets/20211221_Medellin.csv',  'med',',');
SELECT * FROM ingest.fdw_generate_direct_csv('/home/claiton/A4O_Datasets/20211221_Bogota_S00.csv','bg0',',');
SELECT * FROM ingest.fdw_generate_direct_csv('/home/claiton/A4O_Datasets/20211221_Bogota_S01.csv','bg1',',');
SELECT * FROM ingest.fdw_generate_direct_csv('/home/claiton/A4O_Datasets/20211221_Bogota_S02.csv','bg2',',');

DROP TABLE IF EXISTS pts_medellin_bogota;

CREATE TABLE pts_medellin_bogota AS
(
    SELECT id, ST_SetSRID(ST_MakePoint(lon::float, lat::float), 4326) AS geom,  jsonb_build_object('number', number,'street',street,'city',city,'district',district,'region',region,'postcode',postcode,'hash',hash,'cbml',cbml,'tipo_via',tipo_via,'tipo_cruce',tipo_cruce,'codigo_man',codigo_man,'codigo_bar',codigo_bar,'nombre_bar',nombre_bar,'codigo_com',codigo_com,'nombre_com',nombre_com,'via_name',via_name,'address',address,'display_name',display_name) AS properties FROM med
)

UNION

(
    SELECT id, ST_SetSRID(ST_MakePoint(lon::float, lat::float), 4326) AS geom,  jsonb_build_object('number', number,'street',street,'city',city,'district',district,'region',region,'postcode',postcode,'hash',hash,'nombre_bar',nombre_bar,'via_name',via_name,'address',address,'display_name',display_name) AS properties FROM bg0
)

UNION

(
    SELECT id, ST_SetSRID(ST_MakePoint(lon::float, lat::float), 4326) AS geom,  jsonb_build_object('number', number,'street',street,'city',city,'district',district,'region',region,'postcode',postcode,'hash',hash,'nombre_bar',nombre_bar,'via_name',via_name,'address',address,'display_name',display_name) AS properties FROM bg1
)

UNION

(
    SELECT id, ST_SetSRID(ST_MakePoint(lon::float, lat::float), 4326) AS geom,  jsonb_build_object('number', number,'street',street,'city',city,'district',district,'region',region,'postcode',postcode,'hash',hash,'nombre_bar',nombre_bar,'via_name',via_name,'address',address,'display_name',display_name) AS properties FROM bg2
)
;
```

Se necessário mover a tabela de uma base para outra, usar, por exemplo:

`pg_dump -t pts_medellin_bogota postgres://postgres@localhost/ingest1 | psql postgres://postgres@localhost/co_ba`

head de tabelas:

```
$ head 20211221_Bogota_S00.csv 
id,lon,lat,number,street,city,district,region,postcode,hash,nombre_bar,via_name,address,display_name
AAA0230PDFZPD01,-74.157843,4.576187,68D 56S,KR 48F,Bogota,null,DC,111931-445,null,VERONA,||TV 72,KR 48F #68D 56S,Carrera 48F 68D 56S VERONA
AAA0229NEKLPD02,-74.156429,4.576397,48B 05,CL 68B S,Bogota,null,DC,111931-450,null,VERONA,||CL 68B S,CL 68B S #48B 05,Calle 68B 48B 05 VERONA
AAA0147XRDMPD01,-74.170571,4.572092,IN 1,KR 73B,Bogota,null,DC,111931-343,null,CARACOLI,||KR 74A,KR 73B #IN 1,Carrera 73B IN 1 CARACOLI
AAA0063PDMRPD02,-74.104505,4.683556,65A 13,KR 77,Bogota,null,DC,111071-209,null,VILLA LUZ,||KR 77,KR 77 #65A 13,Carrera 77 65A 13 VILLA LUZ
AAA0063PDLFPD02,-74.10448,4.683589,65A 19,KR 77,Bogota,null,DC,111071-209,null,VILLA LUZ,||KR 77,KR 77 #65A 19,Carrera 77 65A 19 VILLA LUZ
AAA0063PDMRPD01,-74.104517,4.683539,65A 11,KR 77,Bogota,null,DC,111071-209,null,VILLA LUZ,||KR 77,KR 77 #65A 11,Carrera 77 65A 11 VILLA LUZ
AAA0063PDPAPD02,-74.105144,4.68389,77 82,CL 65A,Bogota,null,DC,111071-210,null,VILLA LUZ,||CL 65B,CL 65A #77 82,Calle 65A 77 82 VILLA LUZ
AAA0063PDRJPD01,-74.105183,4.684059,65A 10,KR 77A,Bogota,null,DC,111071-210,null,VILLA LUZ,||KR 77A,KR 77A #65A 10,Carrera 77A 65A 10 VILLA LUZ
AAA0006CZRJPD01,-74.09791,4.54616,1F 11 E,CL 46B S,Bogota,null,DC,110441-029,null,CANADA O GUIRA,||CL 46B S,CL 46B S #1F 11 E,Calle 46B 1F 11 E CANADA O GUIRA
```

```
$ head 20211221_Medellin.csv 
id,lon,lat,number,street,city,district,region,postcode,hash,cbml,tipo_via,tipo_cruce,codigo_man,codigo_bar,nombre_bar,codigo_com,nombre_com,via_name,address,display_name
1,-75.538441,6.290093,101C-27 (0104),CR 23,Medellin,null,ANT,050002,null,01120350011,CR,CL,0112035,0112,Carpinelo,01,POPULAR,TRANSVERSAL SUPERIOR,CR 23 #101C-27 (0104),Carrera 23 101C-27 (0104) Carpinelo
2,-75.538229,6.289928,101C-05,CR 23,Medellin,null,ANT,050002,null,01120350001,CR,CL,0112035,0112,Carpinelo,01,POPULAR,TRANSVERSAL SUPERIOR,CR 23 #101C-05,Carrera 23 101C-05 Carpinelo
3,-75.538267,6.289912,23-06,CL 101C,Medellin,null,ANT,050002,null,01120350001,CL,CR,0112035,0112,Carpinelo,01,POPULAR,null,CL 101C #23-06,Calle 101C 23-06 Carpinelo
4,-75.590085,6.288784,90A-36,CL 80B,Medellin,null,ANT,050041,null,07120200006,CL,CR,0712020,0712,Aures No. 2,07,ROBLEDO,null,CL 80B #90A-36,Calle 80B 90A-36 Aures No. 2
5,-75.590002,6.288992,90A-43,CL 80C,Medellin,null,ANT,050041,null,07120200024,CL,CR,0712020,0712,Aures No. 2,07,ROBLEDO,null,CL 80C #90A-43,Calle 80C 90A-43 Aures No. 2
6,-75.590048,6.289026,90A-49,CL 80C,Medellin,null,ANT,050041,null,07120200023,CL,CR,0712020,0712,Aures No. 2,07,ROBLEDO,null,CL 80C #90A-49,Calle 80C 90A-49 Aures No. 2
7,-75.590058,6.289034,90A-51,CL 80C,Medellin,null,ANT,050041,null,07120200023,CL,CR,0712020,0712,Aures No. 2,07,ROBLEDO,null,CL 80C #90A-51,Calle 80C 90A-51 Aures No. 2
8,-75.538223,6.289904,101C-03,CR 23,Medellin,null,ANT,050002,null,01120350020,CR,CL,0112035,0112,Carpinelo,01,POPULAR,TRANSVERSAL SUPERIOR,CR 23 #101C-03,Carrera 23 101C-03 Carpinelo
9,-75.540566,6.287655,25C-20,CL 99A,Medellin,null,ANT,050002,null,01120180005,CL,CR,0112018,0112,Carpinelo,01,POPULAR,VIA LOS MORENOS,CL 99A #25C-20,Calle 99A 25C-20 Carpinelo
```