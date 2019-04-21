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

Get start or/and end point from lineString
```
SELECT 
  ST_AsText(ST_StartPoint(course)), 
  ST_AsText(ST_EndPoint(course)) 
FROM sf_selected_railways 
WHERE id = 1;
```

Get count of point of lineString
```
SELECT 
  id,
  ST_Npoints(course) 
FROM sf_selected_railways 
ORDER BY 2 DESC;
```

GET lineStrings where points > 100
```
SELECT count(*) FROM sf_bicycle_routes WHERE ST_Npoints(course)> 100
```
Get length line string in degrees
```
SELECT 
  ST_Length(course) 
FROM sf_selected_railways 
WHERE id = 1
```

Get length of linestring in meters
```
SELECT 
  ST_Length(ST_Transform(course,26910)) 
FROM sf_selected_railways 
WHERE id = 1

// 26910 it is SRID
```
Get Routes where start and end point are equals
```
SELECT Count(*) FROM sf_bicycle_routes 
WHERE ST_StartPoint(course) = ST_EndPoint(course)
```
Calculate perimeter of a polygon
```
SELECT 
  ST_Perimeter(
    ST_Transform(
      boundaries,26910))
FROM sf_hotels 
WHERE id = 1;
```

Calculate area of a polygon
```
SELECT 
  ST_Area(
    ST_Transform(boundaries,26910))
FROM sf_hotels
WHERE id = 1;
```