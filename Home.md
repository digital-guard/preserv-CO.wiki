Welcome to the preserv-CO wiki!

## divisões admin

```sql
SELECT tags->'DANE:departamento' AS cod_departamento, count(*) n
 FROM planet_osm_polygon 
 WHERE tags->'boundary'='administrative' and tags->'admin_level'='6' and tags?'DANE:departamento' group by tags->'DANE:departamento' order by tags->'DANE:departamento';
```

cod_departamento |  n  
-----------------|-----
11               |   1
 13               |  38
 15               | 117
 17               |  25
 18               |   4
 19               |  38
 20               |  19
 23               |  15
 25               |  94
 27               |  16
 41               |  16
 44               |  15
 47               |  28
 5                | 103
 50               |  28
 52               |  58
 54               |  35
 63               |   6
 66               |   7
 68               |  87
 70               |  18
 73               |  26
 76               |  36
 8                |  23
 81               |   7
 85               |  18
 86               |   4
 91               |   4
 94               |   1
 95               |   4
 97               |   3
 99               |   4
