coordinates to human string:
```
select st_astext(coordinates) from sf_atms 
```

Find the Point
```
SELECT
  coordinates
FROM sf_atms
WHERE coordinates = ST_GeomFromText(
  'POINT(-122.432969999999997 37.468980000000002)',
   4326)

//4326 it is SRID
```
