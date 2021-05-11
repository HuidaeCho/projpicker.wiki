# PROJ Documentation and standards

PROJ implements the standard ISO19111 per [OSGEO](https://www.osgeo.org/projects/proj/)
* [ISO19111](https://docs.opengeospatial.org/as/18-005r4/18-005r4.html)

Full tech paper for PROJ.8.0.1 as of May 8th, 2021
* [PROJ coordinate transformation software library - Release 8.0.1](https://raw.githubusercontent.com/OSGeo/proj.4/gh-pages/proj.pdf)

Spatialite documentation of *key* updates from PROJ.4 to PROJ.6, i.e. change from proj-strings to WKT (ISO19162).
* [Update of "PROJ.6"](https://www.gaia-gis.it/fossil/libspatialite/info/e398b268f955f3e9b34fc6be4fe57cad7751adfa)

## ISO 19162 - WKT
* [ISO 19162 - Geographic information — Well known text representation of coordinate reference systems](http://docs.opengeospatial.org/is/18-010r7/18-010r7.html)

With in the WKT string, each object is comprised of a key word followed by a set of attributes. Delimeters which enclose each object are normally `[...]`. The `PROJ` library uses the same.

Key works are case insensitive but will be in upper case when human readability is important.



## CRS Tables

``proj.db`` has 5 tables corresponding to various coordinate reference systems.

```bash
sqlite3 /usr/share/proj/proj.db ".tables" | grep crs
```

* ``compound_crs``
* ``crs_view``
* ``geodetic_crs``
* ``projected_crs``
* ``vertical_crs``

In order of importance: 
1. Projected coordinate systems (`projected_crs`)
2. Geodetic coordinate systems (`geodetic_crs`)
3. Vertical coordinate systems (`vertical_crs`)
4. Compound coordinate systems (`compound_crs`)

### projected_crs

"Derived from a CRS with a geodetic reference frame by applying the coordinate conversion known as a map projection." - ISO191111