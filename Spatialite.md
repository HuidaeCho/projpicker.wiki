Right now, I am constructing spatialite calls directly from the sqlite3 module.

This means that we have to convert our geometry to Spatialite geometry syntax. This can be done by removing every other comma and by removing all braces/brackets except the outside ones.

An example insert with spatialite will be 
```sql
insert into projbbox (auth_code, name, Geometry) values (1, '1',  GeomFromText('POLYGON((101.23 171.82, 201.32 101.5, 215.7 201.953, 101.23 171.82))')
```
To read it we use
```sql
select auth_code, name, AsText(geom) from projbbox
```