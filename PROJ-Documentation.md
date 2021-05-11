# PROJ Documentation and standards

PROJ implements the standard ISO19111 per [OSGEO](https://www.osgeo.org/projects/proj/)
* [ISO19111](https://docs.opengeospatial.org/as/18-005r4/18-005r4.html)

Full tech paper for PROJ.8.0.1 as of May 8th, 2021
* [PROJ coordinate transformation software library - Release 8.0.1](https://raw.githubusercontent.com/OSGeo/proj.4/gh-pages/proj.pdf)

Spatialite documentation of *key* updates from PROJ.4 to PROJ.6, i.e. change from proj-strings to WKT (ISO19162).
* [Update of "PROJ.6"](https://www.gaia-gis.it/fossil/libspatialite/info/e398b268f955f3e9b34fc6be4fe57cad7751adfa)

## ISO 19162 - WKT
* [ISO 19162 - Geographic information — Well known text representation of coordinate reference systems](http://docs.opengeospatial.org/is/18-010r7/18-010r7.html)

## WKT Characteristics

Within the WKT string, each object is comprised of a key word followed by a set of attributes. Delimiters which enclose each object are normally `[...]`. The `PROJ` library uses the same.

Key words are case insensitive but will be in upper case when human readability is important.

The `PROJJSON` format introduced in `PROJ.6` follows the WKT format as close as possible.

### Usage attribute

*optional attribute** which includes both `scope` and `extent`. `Extent` may consist of one or more of area textual description, area bounding box, vertical extent and/or temporal extent.

WKT Examples:
* EPSG:9674
```bash
USAGE[
    SCOPE["Forestry."],
    AREA["United States (USA) - Oregon and Washington."],
    BBOX[41.98,-124.79,49.05,-116.47]],
```
* EPSG:4326
```bash
USAGE[
    SCOPE["Horizontal component of 3D system."],
    AREA["World."],
    BBOX[-90,-180,90,180]],
```

PROJJSON Examples:
* EPSG:9674
```json
  "scope": "Forestry.",
  "area": "United States (USA) - Oregon and Washington.",
  "bbox": {
    "south_latitude": 41.98,
    "west_longitude": -124.79,
    "north_latitude": 49.05,
    "east_longitude": -116.47
```
* EPSG:4326
```json
  "scope": "Horizontal component of 3D system.",
  "area": "World.",
  "bbox": {
    "south_latitude": -90,
    "west_longitude": -180,
    "north_latitude": 90,
    "east_longitude": 180
```


#### Scope 

Scope describes purpose and uses for which a CRS, datum, etc is applied. Within the WKT scope will be seen by `SCOPE["Map usage"]`.

#### Extent

Extent describes spatial applicability of a crs, datum, etc. 

Horizontal extent can be described by description and/or geographic bounding box, but **not** by polygon due to string length considerations. 

##### Area 

AREA is an **optional attribute** which describes a geographic are over which a crs or coordinate operation is applicable. I.e for  `EPSG:2000` 

##### Geographic bounding box

Describes "north up" area. It is an approximate description of location. Precision of two decimal places.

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

This table will contain all projections designed to represent a localized region.

Count of all EPSG codes in `projected_crs`
```bash
sqlite3 /usr/share/proj/proj.db "SELECT code FROM projected_crs WHERE auth_name = 'EPSG';" | wc
   5120    5120   27068
```

### geodetic_crs

Contains global coordinate systems 

```bash
sqlite3 /usr/share/proj/proj.db "SELECT code FROM geodetic_crs WHERE auth_name = 'EPSG';" | wc
   1063    1063    5315
```

e.g. EPSG:4326

```bash
sqlite3 /usr/share/proj/proj.db "SELECT code FROM geodetic_crs WHERE auth_name = 'EPSG';" | grep 4326
4326
```
