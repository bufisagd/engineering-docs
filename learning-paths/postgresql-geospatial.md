---
description: A domain path for vector, raster, topology, 3D, and routing data in PostgreSQL 18 with PostGIS and pgRouting.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, geospatial]
last_reviewed:
---

# Geospatial data on PostgreSQL learning path

PostGIS adds maps and locations to PostgreSQL. It answers questions such as "which shops are within two kilometres?" or "which district is this address in?" With its extra extensions, and with pgRouting, it also works with elevation grids, shared borders, 3D buildings, and routes.

Many mistakes give no error. A query with the wrong coordinate system runs well and returns a wrong distance, so always check results on a map.

## Who this is for

DBAs who support teams that work with maps, deliveries, land, or networks.

## Prerequisites

- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- The free map program [QGIS](https://qgis.org/) on your computer
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Choose the right type and coordinate system
- Write correct spatial queries, and check them on a map
- Make spatial queries fast
- Load and analyse raster data, such as elevation
- Keep shared borders correct with topology
- Store and measure 3D shapes
- Find routes and travel times with pgRouting
- Load, clean, upgrade, and back up spatial data

## The stages

| Stage | Focus | Level | Needed by |
|---|---|---|---|
| [1](#stage-1-first-map) | First map | Beginner | Everyone |
| [2](#stage-2-coordinates-and-correct-answers) | Coordinates and correct answers | Intermediate | Everyone |
| [3](#stage-3-fast-queries) | Fast queries | Intermediate | Everyone |
| [4](#stage-4-raster) | Raster | Intermediate | Teams with elevation, weather, or satellite data |
| [5](#stage-5-topology) | Topology | Advanced | Teams with land parcels or borders |
| [6](#stage-6-3d-geometry) | 3D geometry | Advanced | Teams with buildings, pipes, or city models |
| [7](#stage-7-routing-with-pgrouting) | Routing with pgRouting | Intermediate | Teams with deliveries or networks |
| [8](#stage-8-operations) | Operations | Advanced | Everyone |

```mermaid
flowchart LR
    S1[1. First map] --> S2[2. Coordinates] --> S3[3. Fast queries]
    S3 --> S4[4. Raster] --> S8[8. Operations]
    S3 --> S5[5. Topology] --> S8
    S3 --> S6[6. 3D geometry] --> S8
    S3 --> S7[7. Routing] --> S8
```

Stages 4 to 7 don't depend on each other. With your mentor, choose at least one that matches your team's data, in any order.

## Extensions and versions

Each kind of data has its own extension. Install only the ones you need.

| Extension | Adds | Stage |
|---|---|---|
| `postgis` | Points, lines, polygons, and spatial indexes | 1 |
| `postgis_raster` | Grids of values | 4 |
| `postgis_topology` | Shared borders | 5 |
| `postgis_sfcgal` | Advanced 3D functions | 6 |
| `pgrouting` | Routes in a network | 7 |

Functions change between versions, and many older articles use functions that no longer exist. The manual links in this path open the newest version. Run `SELECT postgis_full_version();` and `SELECT pgr_version();`, and compare the results with the "Availability" and "Changed" notes on each manual page.

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: First map

| Topic | What to learn | Resource |
|---|---|---|
| Workshop | A complete course with data. Use it through all stages. | [Introduction to PostGIS](https://postgis.net/workshops/postgis-intro/) |
| Shapes | Points, lines, polygons, and collections of them | [Geometries](https://postgis.net/workshops/postgis-intro/geometries.html) |
| Tables | Declare the shape type and SRID in the column, such as `geometry(Point, 4326)` | [Data management](https://postgis.net/docs/using_postgis_dbmanagement.html) |
| Loading data | Files from other systems | [Loading spatial data](https://postgis.net/workshops/postgis-intro/loading_data.html), [ogr2ogr](https://gdal.org/en/stable/programs/ogr2ogr.html) |
| Open data | Roads and buildings for a country or region. Read the licence first. | [OpenStreetMap extracts](https://download.geofabrik.de/), [Licence](https://www.openstreetmap.org/copyright) |

**Practice:** load the workshop data, and show one table in QGIS. Add a point for your office.

**You are done when** the point is in the right place on the map. If it is in the sea, check whether you swapped longitude and latitude.

## Stage 2: Coordinates and correct answers

This is the most important stage. Most wrong results start here.

| Topic | What to learn | Resource |
|---|---|---|
| Coordinate systems | What an SRID is, and how to convert between them | [Projecting data](https://postgis.net/workshops/postgis-intro/projection.html) |
| Geometry or geography | Flat or round earth, and the unit of the result | [Geography](https://postgis.net/workshops/postgis-intro/geography.html) |
| Relationships | Inside, touching, crossing, near | [Spatial relationships](https://postgis.net/workshops/postgis-intro/spatial_relationships.html), [Spatial joins](https://postgis.net/workshops/postgis-intro/joins.html) |
| Valid shapes | Find and repair broken polygons | [Validity](https://postgis.net/workshops/postgis-intro/validity.html), [ST_MakeValid](https://postgis.net/docs/ST_MakeValid.html) |

Remember two common mistakes:

- `ST_SetSRID` only changes the label. `ST_Transform` changes the coordinates.
- Web Mercator (SRID 3857) is for showing maps. Its distances and areas are wrong far from the equator.

**Practice:** measure the distance between two cities in three ways: geometry in SRID 4326, a local projected system, and geography. Compare them with a known distance.

**You are done when** you can explain all three numbers, and why one of them is not in metres.

## Stage 3: Fast queries

| Topic | What to learn | Resource |
|---|---|---|
| Spatial indexes | A fast check with boxes, then an exact check | [Spatial indexing](https://postgis.net/workshops/postgis-intro/indexing.html) |
| Distance searches | Use `ST_DWithin` instead of comparing `ST_Distance` | [ST_DWithin](https://postgis.net/docs/ST_DWithin.html), [Nearest neighbours](https://postgis.net/workshops/postgis-intro/knn.html) |
| Large shapes | Split big polygons, so that the index helps more | [ST_Subdivide](https://postgis.net/docs/ST_Subdivide.html), [Performance tips](https://postgis.net/docs/performance_tips.html) |
| Order on disk | Store rows that are close on the map close on disk | [Clustering on indices](https://postgis.net/workshops/postgis-intro/clusterindex.html) |
| Maps on the web | Send map tiles directly from the database | [ST_AsMVT](https://postgis.net/docs/ST_AsMVT.html), [ST_AsMVTGeom](https://postgis.net/docs/ST_AsMVTGeom.html) |

A function around the column, such as `ST_Transform(geom, 3857)`, stops PostgreSQL from using a normal index on `geom`. Transform the search value instead, or create an index on the expression.

**Practice:** find all points inside a set of large, detailed polygons. Measure it without an index, with an index, and after splitting the polygons.

**You are done when** you can show three plans and times, and the results are the same each time.

## Stage 4: Raster

A raster is a grid of cells, where each cell holds a value, such as height, temperature, or a colour. PostGIS stores a large raster as many small tiles, one tile per row.

**Learn the basics**

| Topic | What to learn | Resource |
|---|---|---|
| The idea | Bands, cell size, and cells without data (NODATA) | [Workshop: rasters](https://postgis.net/workshops/postgis-intro/rasters.html) |
| Inspecting files | Read the SRID, cell size, and NODATA value before you load | [gdalinfo](https://gdal.org/en/stable/programs/gdalinfo.html) |
| Preparing files | Convert the coordinate system or cell size of a file | [gdalwarp](https://gdal.org/en/stable/programs/gdalwarp.html) |
| Loading | Use `raster2pgsql` with tiles, an index, and constraints | [Raster data management](https://postgis.net/docs/using_raster_dataman.html) |

**Ask questions**

| Topic | What to learn | Resource |
|---|---|---|
| Value at a point | The height of one location | [ST_Value](https://postgis.net/docs/RT_ST_Value.html) |
| Values in an area | Cut a raster with a polygon, then calculate the average or maximum | [ST_Clip](https://postgis.net/docs/RT_ST_Clip.html), [ST_SummaryStats](https://postgis.net/docs/RT_ST_SummaryStats.html) |
| Calculations | Make a new raster from one or two others | [ST_MapAlgebra](https://postgis.net/docs/RT_ST_MapAlgebra.html), [ST_Reclass](https://postgis.net/docs/RT_ST_Reclass.html) |
| Terrain | Slope and contour lines from heights | [ST_Slope](https://postgis.net/docs/RT_ST_Slope.html), [ST_Contour](https://postgis.net/docs/RT_ST_Contour.html) |

**Run it well**

| Topic | What to learn | Resource |
|---|---|---|
| Tile size | Small tiles make small searches faster, but create more rows | [ST_Tile](https://postgis.net/docs/RT_ST_Tile.html) |
| Constraints | Make sure that all tiles have the same SRID and cell size | [AddRasterConstraints](https://postgis.net/docs/RT_AddRasterConstraints.html) |
| Overviews | Smaller copies for zoomed-out maps, made with the `-l` option of `raster2pgsql` | [Raster data management](https://postgis.net/docs/using_raster_dataman.html) |
| Inside or outside the database | Store the cells in the table, or only a path to a file | [Out-db rasters](https://postgis.net/docs/postgis_enable_outdb_rasters.html) |
| Allowed file formats | All GDAL formats are off by default. Turn on only what you need. | [GDAL drivers](https://postgis.net/docs/postgis_gdal_enabled_drivers.html) |

Remember three common mistakes:

- A wrong NODATA value counts empty cells as real values, such as a height of -9999, and changes every average.
- With out-db rasters on, any role that can run SQL can make the server open files with the rights of the PostgreSQL user. Keep them off in databases with untrusted users.
- A database backup holds only the path of an out-db raster. Back up the files separately.

A raster doesn't have to be in the database. If nobody joins it with tables, files such as [Cloud Optimized GeoTIFF](https://gdal.org/en/stable/drivers/raster/cog.html) are often simpler and cheaper.

**Practice:** load an elevation file for a small area, for example from the [Copernicus DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM). Read the licence first. Find the height of ten points, and the average height and steepest slope of three districts. Then load the same file with a different tile size, and compare the query times and table sizes.

**You are done when** the ten heights match QGIS, you can explain how you handled NODATA, and you can defend your tile size with numbers.

## Stage 5: Topology

Normal polygons each store their own copy of a shared border. If one copy changes, a gap or an overlap appears. A topology stores each border once, and the polygons on both sides use it.

| Topic | What to learn | Resource |
|---|---|---|
| The idea | Nodes, edges, and faces | [Workshop: topology](https://postgis.net/workshops/postgis-intro/topology.html) |
| A lighter choice first | Check, repair, and simplify polygons with shared borders, without a topology | [ST_CoverageInvalidEdges](https://postgis.net/docs/ST_CoverageInvalidEdges.html), [ST_CoverageClean](https://postgis.net/docs/ST_CoverageClean.html), [ST_CoverageSimplify](https://postgis.net/docs/ST_CoverageSimplify.html) |
| Creating one | Choose the SRID and the precision | [CreateTopology](https://postgis.net/docs/CreateTopology.html) |
| Layers | Connect your own table to the topology | [AddTopoGeometryColumn](https://postgis.net/docs/AddTopoGeometryColumn.html), [toTopoGeom](https://postgis.net/docs/toTopoGeom.html) |
| Checking | Find errors, and see a summary | [ValidateTopology](https://postgis.net/docs/ValidateTopology.html), [TopologySummary](https://postgis.net/docs/TopologySummary.html) |
| Simplifying | Remove detail without making gaps | [ST_Simplify for topology](https://postgis.net/docs/TP_ST_Simplify.html) |
| Backup and restore | Export one topology with `pgtopo_export`, and load it with `pgtopo_import` | [Topology manual](https://postgis.net/docs/Topology.html) |

**Which one to use:**

| Your need | Choose |
|---|---|
| Show, search, or join polygons | Normal polygons |
| Receive finished borders, and check or simplify them | Coverage functions |
| Edit shared borders often, and never allow a gap | Topology |

Remember two common mistakes:

- The tolerance decides which points are joined together. If it is too large, small shapes disappear. If it is too small, gaps stay.
- Before PostGIS 3.7, a tolerance of `0` meant "use the precision of the topology". From 3.7, it really means zero, and `-1` means "use the precision". Check old scripts.

**Practice:** invent ten land parcels, with one small gap and one small overlap. Find both faults with the coverage functions. Then load the parcels into a topology, repair them, and move one shared border. Simplify the parcels twice: as normal polygons, and through the topology.

**You are done when** `ValidateTopology` returns no rows, moving the border changed both neighbours, and you can show the gaps that appeared in only one of the two simplified versions.

## Stage 6: 3D geometry

First learn the difference between two things. A point with a height (Z) is a normal shape with one extra number. A solid, such as a building, is a closed set of surfaces with a volume.

**Learn the basics**

| Topic | What to learn | Resource |
|---|---|---|
| The idea | Z values, 3D types, and 3D functions | [Workshop: 3-D](https://postgis.net/workshops/postgis-intro/3d.html) |
| Distance | The difference between `ST_Distance` and 3D distance | [ST_3DDistance](https://postgis.net/docs/ST_3DDistance.html), [ST_3DDWithin](https://postgis.net/docs/ST_3DDWithin.html) |
| Surfaces | Polyhedral surfaces and TINs, and whether a surface is closed | [ST_IsClosed](https://postgis.net/docs/ST_IsClosed.html) |
| 3D indexes | The normal index ignores height. Use `gist_geometry_ops_nd` for 3D searches. | [Data management](https://postgis.net/docs/using_postgis_dbmanagement.html) |

**Work with solids**

| Topic | What to learn | Resource |
|---|---|---|
| SFCGAL | What the extension adds. Its functions start with `CG_`; older `ST_` names are deprecated. | [SFCGAL functions](https://postgis.net/docs/reference_sfcgal.html) |
| Making buildings | Give a flat outline a height | [CG_Extrude](https://postgis.net/docs/CG_Extrude.html), [CG_MakeSolid](https://postgis.net/docs/CG_MakeSolid.html) |
| Measuring | Volume, and the space that two solids share | [CG_Volume](https://postgis.net/docs/CG_Volume.html), [CG_3DIntersection](https://postgis.net/docs/CG_3DIntersection.html) |
| Showing | See the shapes in 3D | [QGIS 3D map view](https://docs.qgis.org/latest/en/docs/user_manual/map_views/3d_map_view.html), [ST_AsX3D](https://postgis.net/docs/ST_AsX3D.html) |

**Know that these exist**

| Topic | What to learn | Resource |
|---|---|---|
| City models | Formats and a ready-made schema for whole cities | [CityJSON](https://www.cityjson.org/), [3D City Database](https://github.com/3dcitydb/3dcitydb) |
| Laser scans | Millions of measured points, stored in groups | [pgPointcloud](https://github.com/pgpointcloud/pointcloud) |

Remember three common mistakes:

- `ST_Distance` ignores height, and gives no warning.
- In SRID 4326, X and Y are degrees, but Z is usually metres. A 3D distance mixes them and means nothing. Use a projected system in metres first.
- Heights can start from sea level, from the ground, or from a mathematical model of the earth. The difference can be tens of metres. Write down which one each table uses.

**Practice:** take 20 building outlines in a projected system. Give each a height, make solids, and calculate their volumes. Then add an invented pipe under the ground, and find the buildings within five metres of it, first in 2D and then in 3D.

**You are done when** each volume equals the outline area multiplied by the height, and you can explain every building that is in the 2D result but not in the 3D result.

## Stage 7: Routing with pgRouting

pgRouting finds paths in a network. It works with a graph: edges (streets) that connect nodes (crossings), where each edge has a cost. It uses only the graph, so a wrong graph gives a wrong route without an error.

**Build the graph**

| Topic | What to learn | Resource |
|---|---|---|
| The idea | `source`, `target`, `cost`, and `reverse_cost` | [pgRouting concepts](https://docs.pgrouting.org/latest/en/pgRouting-concepts.html), [Sample data](https://docs.pgrouting.org/latest/en/sampledata.html) |
| Splitting streets | Streets must end at each crossing, or no turn is possible there | [pgr_separateCrossing](https://docs.pgrouting.org/latest/en/pgr_separateCrossing.html), [pgr_separateTouching](https://docs.pgrouting.org/latest/en/pgr_separateTouching.html) |
| Nodes | Make the crossings, and fill in `source` and `target` | [pgr_extractVertices](https://docs.pgrouting.org/latest/en/pgr_extractVertices.html), [Build a routing topology](https://docs.pgrouting.org/latest/en/pgRouting-concepts.html#build-a-routing-topology) |
| Checking | Find parts that are not connected to the rest | [pgr_connectedComponents](https://docs.pgrouting.org/latest/en/pgr_connectedComponents.html), [Check the topology](https://docs.pgrouting.org/latest/en/pgRouting-concepts.html#check-the-routing-topology) |
| Costs | Use length, or travel time from length and speed. A negative cost closes that direction. | [Adjust costs](https://docs.pgrouting.org/latest/en/pgRouting-concepts.html#adjust-costs) |

**Ask questions**

| Question | Resource |
|---|---|
| What is the shortest path? | [pgr_dijkstra](https://docs.pgrouting.org/latest/en/pgr_dijkstra.html), [pgr_aStar](https://docs.pgrouting.org/latest/en/pgr_aStar.html) |
| What are good alternatives? | [pgr_KSP](https://docs.pgrouting.org/latest/en/pgr_KSP.html) |
| How far can I get in ten minutes? | [pgr_drivingDistance](https://docs.pgrouting.org/latest/en/pgr_drivingDistance.html) |
| How far is each shop from each customer? | [pgr_dijkstraCostMatrix](https://docs.pgrouting.org/latest/en/pgr_dijkstraCostMatrix.html) |
| In which order should I visit these places? The answer is good, but not always the best. | [pgr_TSP](https://docs.pgrouting.org/latest/en/pgr_TSP.html) |
| What if some turns are forbidden? | [pgr_trsp](https://docs.pgrouting.org/latest/en/pgr_trsp.html) |
| What if I start in the middle of a street? | [pgr_findCloseEdges](https://docs.pgrouting.org/latest/en/pgr_findCloseEdges.html), [pgr_withPoints](https://docs.pgrouting.org/latest/en/pgr_withPoints.html) |

**Make it fast**

| Topic | What to learn | Resource |
|---|---|---|
| Smaller graphs | Each call reads all edges that your inner query returns. Limit them to the area you need. | [Performance tips](https://docs.pgrouting.org/latest/en/pgRouting-concepts.html#performance-tips) |
| Contraction | Remove dead ends and simple nodes before you search | [pgr_contraction](https://docs.pgrouting.org/latest/en/pgr_contraction.html) |

Remember three common mistakes:

- Two lines that cross on the map are not always a crossing. A bridge passes over a road, so splitting there makes a turn that doesn't exist.
- If the edge length comes from SRID 4326, the cost is in degrees, and the route can be wrong.
- Many older guides use `pgr_createTopology`, `pgr_nodeNetwork`, or `pgr_analyzeGraph`. pgRouting 4.0 removed them. See the [migration guide](https://docs.pgrouting.org/latest/en/migration.html).

The "routing topology" of pgRouting is not the PostGIS topology of stage 5. They are separate, and you don't need one for the other. For a longer course, use the [pgRouting workshop](https://workshop.pgrouting.org/latest/en/index.html), but check its functions against your version.

**Practice:** load the streets of one town from OpenStreetMap, and build a graph. Find the shortest and the fastest route between two places. Close one street and make another one-way, then repeat. Draw the area that a driver can reach in ten minutes.

**You are done when** the graph has no unexplained separate parts, each route follows real streets in QGIS and respects the closed and one-way streets, and you can explain each difference from another route planner.

## Stage 8: Operations

| Topic | What to learn | Resource |
|---|---|---|
| Upgrades | PostGIS has its own versions. Plan them together with PostgreSQL. | [PostGIS administration](https://postgis.net/docs/postgis_administration.html), [Upgrade function](https://postgis.net/docs/PostGIS_Extensions_Upgrade.html), [Release notes](https://postgis.net/docs/release_notes.html) |
| pgRouting upgrades | It is a separate extension, with its own upgrade and its own removed functions | [pgRouting release notes](https://docs.pgrouting.org/latest/en/release_notes.html) |
| Topology upgrades | Moving from a version before 3.6 can damage topology columns. Know the repair function first. | [FixCorruptTopoGeometryColumn](https://postgis.net/docs/FixCorruptTopoGeometryColumn.html) |
| Large loads | Load first, build indexes later | [Populating a database](https://www.postgresql.org/docs/18/populate.html), [osm2pgsql](https://osm2pgsql.org/doc/manual.html) |
| Privacy | The places a person visits are sensitive data | [Security path](postgresql-security.md) |

**What to check in a backup:**

| Data | Extra step |
|---|---|
| Points, lines, polygons, and 3D shapes | None. A normal backup is enough. |
| Raster stored outside the database | Back up the files too, and restore them to the same path |
| Topology | Also export it with `pgtopo_export`. The manual warns that moving a topology with the normal tools is difficult. |
| Routing graph | Keep the script that builds it, so that you can make it again |

**Practice:** load OpenStreetMap data for a small country or region, and add the data from the optional stages you chose. Back it up, restore it on a server with a newer PostGIS version, and compare the results of five queries. Use at least one query from each optional stage you chose.

**You are done when** all five results match, or you can explain a difference from the release notes, and you have written down the steps of the upgrade in order.

## Final project

Build a small production-like system, and present it to the team:

- A database that combines open data with your own locations
- Five useful questions answered, and each result checked on a map
- At least one part from stages 4 to 7, such as elevation, land parcels, buildings, or routes
- Rules for coordinate systems and valid shapes, enforced with constraints
- A tested backup, and a tested PostGIS upgrade

Your mentor then adds bad data, such as swapped coordinates, a wrong SRID, a broken polygon, a wrong NODATA value, or a street that is not connected. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a point in the right place
- [ ] Stage 2: three distances explained
- [ ] Stage 3: three plans with the same result
- [ ] At least one of these:
  - [ ] Stage 4: ten heights that match the map
  - [ ] Stage 5: a valid topology, with a shared border moved
  - [ ] Stage 6: correct volumes, and a 2D and 3D result explained
  - [ ] Stage 7: routes that follow real streets
- [ ] Stage 8: an upgrade with explained results
- [ ] Final project: presented, and the fault resolved

## Next steps

- Complete another of stages 4 to 7
- Combine with the [performance](postgresql-performance.md) path
- Learn to store locations that change over time with the [time series](postgresql-time-series.md) path
