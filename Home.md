# Welcome to the ProjPicker wiki!

## Project workflow

The project started on May 5, 2021 and will end in July 31, 2021.

1. <del>Understand the database `proj.db`</del>
2. <del>Extract all bboxes from `proj.db`</del>
3. <del>Create a new spatialite database that contains all densified bboxes (number of points as a parameter).</del>
   * Created a sqlite3 database because bboxes are rectangular in lat/long
4. <del>Create spatial indexing</del>
   * rtree-oop: Used the rtree module, but not sure how it handles reversed west and east cross the antimeridian
5. <del>Implement the reverse intersection search from a pair of lat/long to a list of selected densified bboxes</del>
   * Not needed because bboxes are rectangular in lat/long
6. <del>Return all coordinate systems that contain the input lat/long</del>
   * rtree-oop: Supports point intersection
   * main: Supports points, polylines, polygons, and bounding boxes *within* operations
7. Implement GUIs
   * ArcGIS Pro Toolbox
   * Web
   * Desktop

If we have more time,
1. Do research and find major agencies and products
2. Relate coordinate systems with this information
3. Output this information with selected coordinate systems in step 6 above

## Future ideas

1. Heuristic search for a coordinate system using non-lat/long coordinates from an unspecified coordinate system and approximate location names? How can we find that coordinate system?

## Discussions

https://github.com/OSGeo/grass/issues/1253#issuecomment-776849517
> WKT2 has a optional  [EXTENT](https://docs.opengeospatial.org/is/18-010r7/18-010r7.html#29)::BBOX attribute -- "the geographic bounding box is an approximate description of location".
> For a given CRS, it shouldn't be too complicated to implement a qgis-like solution.
> The other way around, all CRS' for a given coordinate, is more complicated as you need some kind of searchable database for this. There is a [SE post](https://gis.stackexchange.com/questions/274670/finding-correct-extent-of-projection) on this topic, see the section "EPSG.io" for possible database solution.