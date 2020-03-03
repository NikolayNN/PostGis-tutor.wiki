coordinates to human string:
```
select st_astext(coordinates) from sf_atms 
```

get X or Y from point ST_Y, ST_X
```
SELECT ST_AsText(coordinates),
ST_Y(coordinates),
ST_X(coordinates)
FROM sf_tram_stops
WHERE transfer_possible = TRUE;
```
Find the Point
```
geometry from text ST_GeomFromText()
```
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
Проверить вхождение геозон в геозону ST_Equals(a,b)
```
SELECT * 
FROM  sf_planning_districts d
JOIN sf_sights s
ON ST_EQUALS(d.boundaries, s.coordinates)
```

Convert lineString(or any shape) from ABC to BCA
```
st_reverse(boundaries)
```
Проверить что формы пересекаются (но не входит одна в одну) ST_Overlaps()
```
SELECT *
FROM sf_selected_railways s1
JOIN sf_selected_railways s2
ON ST_Overlaps(s1.course, s2.course)
```
Проверить, что форма geometryA полностью входит в geometryB ST_Within(geometryA, geometryB)
```
SELECT count(*)
FROM sf_planning_districts pd
JOIN sf_restaurants r
ON pd.name = 'Northeast' and ST_WITHIN(r.coordinates, pd.boundaries)
WHERE r.rating > 4
```

Проверить что форма geometryA содержит форму geometryB ST_Contains(geometryA, geometryB)
Тоже самое что и ST_Within(geometryB, geometryA)
```
SELECT
  sfn.name
FROM sf_planning_districts sfn
JOIN sf_hotels sfh
ON ST_Contains(
  sfn.boundaries,
  sfh.boundaries)
WHERE sfh.name = 'Nebula Hotel'
```
This function checks whether two geometries touch each other at their boundaries ST_Touches(geometryA, geometryB)
```
SELECT 
  *
FROM sf_bicycle_routes s1
JOIN sf_bicycle_routes s2
ON ST_Touches(s1.course, s2.course)

The query above will find all the bicycle routes that connect to 
the another bicycle route at one point.

SELECT distinct d2.name
FROM sf_planning_districts d1
JOIN sf_planning_districts d2
ON d1.name = 'Downtown' and ST_TOUCHES(d1.boundaries, d2.boundaries)

Найти район по соседству
```

Найти любые пересечения или вхождения A в B ST_Intersects(geometryA, geometryB) 
эта функция включает в себя три ST_TOUCHES(), ST_Within, ST_Contains()

```
SELECT 
  COUNT(*) 
FROM sf_planning_districts spd
JOIN sf_bicycle_routes sbr
ON ST_Intersects(
    spd.boundaries,
    sbr.course)
WHERE spd.name = 'Northeast'

This query will return the number of bicycle 
routes that are completely or partially inside 
the Northeast district.
```

It returns the smallest distance between two geometries.
```
SELECT
  ST_Distance(
    ST_Transform(sep.coordinates, 26910),
    ST_Transform(sa.coordinates, 26910)
)
FROM sf_atms sa
JOIN sf_restaurants sep
ON  ST_Distance(
      ST_Transform(sep.coordinates, 26910),
      ST_Transform(sa.coordinates, 26910)) < 5000
WHERE sep.id = 1
```
ST_DWithin тоже что и ST_distance только дополнительно принимает растояние и возвращает true либо false
```
ST_DWithin(
    ST_Transform(
      sep.coordinates, 26910),
    ST_Transform(
      sa.coordinates, 26910),5000)
```

For restaurants with rating above 4.0, show the food_type, name, rating and distance (in meters - name the column distance) from Snooze Resort (id = 208). Show only those restaurants that are less than 10 kilometers away. Order the results by distance in ascending order.

```
SELECT r.food_type, r.name, r.rating, 
	ST_Distance(
    	ST_Transform(r.coordinates, 26910),
  		ST_Transform(h.boundaries, 26910)
    ) as distance
FROM sf_restaurants r
JOIN sf_hotels h
ON ST_DWithin(
	ST_Transform(r.coordinates, 26910),
  	ST_Transform(h.boundaries, 26910), 10000
) and  h.id = 208 and r.rating > 4
order by distance asc
```
