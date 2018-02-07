Following [issue 93 - Switch from Maperitive to Vector format ](../issues/93) here is a capture of related topic

### Contents
* [PostGIS](#postgis)
* [osm2pgsql](#osm2pgsql)
* [GeoServer](#geoserver)

## PostGIS
### Setup for Windows
This setup process must be run from the Administrator account. The setup is based on the [Linux instructions](https://switch2osm.org/serving-tiles/manually-building-a-tile-server-14-04/).
1. Download and execute the [PostgreSQL installer](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads#windows) for your platform. 
    * Consider using "English" or "C" language to avoid incompatibilities in the command line window.
    * Take care to define the appropriate location of the Data Directory.

      <img src="https://user-images.githubusercontent.com/19352733/35317839-58577cbc-00e1-11e8-891b-638fb6ad276d.png" alt="Data Directory default is under the installation directory" width="67%">

    * This is the setup used for this installation

      <img src="https://user-images.githubusercontent.com/19352733/35319935-a28c70a4-00ea-11e8-9f00-1d9007a8491b.png"  width="67%">
      
    * Select the installation of _Spatial Extensions &larr; PostGIS_ in the Stack Builder at the end of the installation.

      <img src="https://user-images.githubusercontent.com/19352733/35326526-9cd9dc36-00ff-11e8-99a0-c2a2b92c7cd7.png"  width="67%">
      
      <img src="https://user-images.githubusercontent.com/19352733/35326810-813154f4-0100-11e8-85db-1b1abdf498d8.png"  width="67%">
      Approve all settings of environment variables and the Raster out of the DB.

4. Create a password file
    * Run `mkdir C:\Users\Administrator\AppData\Roaming\postgresql` 
    * Edit `C:\Users\Administrator\AppData\Roaming\postgresql\pgpass.conf` and enter the postgress and gisuser passwords.

       ```
       localhost:5432:*:postgres:replace_with_postgres_password
       localhost:5432:*:gisuser:replace_with_gisuser_password
       ```
5. Copy the password file to your user account in a reguler (non-Administrator) command prompt
      ```
      copy C:\Users\Administrator\AppData\Roaming\postgresql\pgpass.conf "%USERPROFILE%"\AppData\Roaming\postgresql\pgpass.conf
      ```
6. Run the follow the commands for [creating a user and database](https://wiki.openstreetmap.org/wiki/PostGIS/Installation#Windows_2):
    ```
    "C:\Program Files\PostgreSQL\10\bin\createuser" -P -U postgres gisuser
    "C:\Program Files\PostgreSQL\10\bin\createdb" -U postgres -E UTF8 -O gisuser gis
    "C:\Program Files\PostgreSQL\10\bin\psql" -U postgres --dbname=gis -c "CREATE EXTENSION postgis;"
    "C:\Program Files\PostgreSQL\10\bin\psql" -U postgres --dbname=gis -c "CREATE EXTENSION postgis_topology;"
    ```
    * _Note:_ `createlang -U postgres plpgsql gis`, written in the above link, is not needed in PostgreSQL 9.0 and later.

## osm2pgsql

1. [osm2pgsql](https://github.com/openstreetmap/osm2pgsql/blob/master/docs/usage.md#command-line-usage): Unofficial builds are available from [AppVeyor](https://ci.appveyor.com/project/openstreetmap/osm2pgsql/history). The latest release is [0.92.0](https://ci.appveyor.com/api/projects/openstreetmap/osm2pgsql/artifacts/osm2pgsql_Release.zip?tag=0.92.0).    
   As administrator:
   1. Unzip the archive into `C:\Program Files (x86)`
   2. Run `mkdir C:\libs\share`
   3. Run `mklink /D C:\libs\share\osm2pgsql "C:\Program Files (x86)\osm2pgsql-bin"`
5. From the `Map` directory, populate the database with

   ```
   "C:\Program Files (x86)\osm2pgsql-bin\osm2pgsql.exe" --user gisuser --slim --create --database gis Cache\Hebrew\israel-and-palestine-latest.osm.pbf
   ```

### Misc. Notes
#### Running `pgsql`
Interactive `pgsql` window can be launched from the start button. Command-line `pgsql` can be run from the `bin` sub-dircetory of the Postgres installation directory
#### pgql Code Page Warning
Run `chcp 1252` to avoid
```
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
```
#### pg_restore
Use `-O` or `--no-owner` to skip restoration of object ownership

## GeoServer
Geoserver is a Java-based solution serving raster and vector geo data.

### Setup for Windows
1. Download and install the [**Stable** release](http://geoserver.org/download/). 
   - Consider installing it as a service.
   - Allow MapProxy to use port 8080 by using port 8088 or some other port of your choice. If needed, the port number can be [changed after installation](https://www.esdm.co.uk/how-to-change-the-port-for-geoserver-on-windows-with-jetty) in the registry.

2. If GeoServer was __not__ installed as a service, run`"%GEOSERVER_HOME%"\bin\startup.bat` and wait for the message
   ```
   ...:INFO:oejs.ServerConnector:main: Started ServerConnector@4822d7a1{HTTP/1.1}{0.0.0.0:8088}
   ...:INFO:oejs.Server:main: Started @...ms
   ```

3. Open http://localhost:8080/geoserver/web and login as admin
4. Tile Caching&rarr;[Gridsets](http://localhost:8080/geoserver/web/wicket/bookmarkable/org.geoserver.gwc.web.gridset.GridSetsPage)&rarr;[Create a new gridset](http://localhost:8080/geoserver/web/wicket/bookmarkable/org.geoserver.gwc.web.gridset.GridSetNewPage):

   |Field|Contents|
   |---|---|
   |Name|Web Mercator|
   |Coordinate Reference System|EPSG:3857|
   |Gridset bounds|Compute from maximum extent of CRS|
   |Define grids based on|Scale denominators|

   * Add zoom levels 0 to 19
   * Save

5. [Caching Defaults](http://localhost:8080/geoserver/web/wicket/bookmarkable/org.geoserver.gwc.web.GWCSettingsPage):
   * Enable direct integration with GeoServer WMS
   * Default Cached Gridsets: Add WebMercator and remove all others.
   * Submit

6. [Add a new style ](http://localhost:8080/geoserver/web/wicket/bookmarkable/org.geoserver.wms.web.data.StyleNewPage) if needed.
   * Upload a style file
      * Browse ...
      * Upload ...
      * Validate
      * Submit
7. Services&rarr;[WMTS](http://localhost:8080/geoserver/web/wicket/bookmarkable/org.geoserver.gwc.web.wmts.WMTSAdminPage)
   * Enable WMTS
   * Submit
4. DatacWorkspaces&rarr;[Add new workspace](http://localhost:8088/geoserver/web/wicket/bookmarkable/org.geoserver.web.data.workspace.WorkspaceNewPage) named "osm" and make it the default.    

   |Field|Contents|
   |---|---|
   |Name|PostGIS|
   |Namespace|https://postgis.net|
   |Default workspace|_yes_|

5. Data&rarr;Stores&rarr;[Add new store](http://localhost:8080/geoserver/web/wicket/bookmarkable/org.geoserver.web.data.store.NewDataPage)&rarr;PoatGIS for the PostGIS data

   |Field|Contents|
   |---|---|
   |Data source name|PostGIS|
   |Description|PostGIS data|
   |Database|gis|
   |User|gisuser|
   |Password|_The gisuser password_|
6. Data&rarr;Layers&rarr;[Add a new layer](http://localhost:8080/geoserver/web/wicket/bookmarkable/org.geoserver.web.data.layer.NewLayerPage)&rarr; Add layer from: `osm:osm2pgsl`. For of the layers: planet_osm_line, planet_osm_point, planet_osm_polygon, and planet_osm_roads: click `Publish`
   * Data tab
      2. Declared SRS: EPSG:3857
      3. If native SRS is different, SRS Handling: Reproject native to declared
      4. Native Bounding Box: Compute from data
      5. Lat/Lon Bounding Box: Compute from native bounds
   * Publishing tab
      * Choose Default Style
   * Tile Caching
      * No alternate styles
      * Published zoom levels
      * Cached zoom levels
   * Save

### Misc. Notes
#### Fix for Java updates
Java executable is hard-coded into `startup.bat`. To avoid issues when Java is updated, use `"%JAVA_HOME%\bin\java.exe"` 
#### Tile numbers compatibility with OSM
GeoServer usually numbers the tiles from the South West corner, while OSM and Google use the North West corner.
Google-compatible tile numbers are available through the [GMaps service](http://geowebcache.org/docs/current/services/gmaps.html) of GeoWebCache. For example:
```
http://localhost:8080/geoserver/gwc/service/gmaps?layers=nurc:Arc_Sample&zoom=1&x=0&y=0&format=image/png
```

## OSGeo4W64 
### Installation
Download and run the [​64bit](http://download.osgeo.org/osgeo4w/osgeo4w-setup-x86_64.exe) OSGeo4W network installer
- "Express Desktop Install"
- "Install from Internet"
- "C:\OSGeo4W64" as root directory for all users

## MapProxy 
### Installation
Based on [MapProxy installation on OSGeo4W](https://mapproxy.org/docs/latest/install_osgeo4w.html)
Run the osgeo4w shell: `C:\OSGeo4W64\OSGeo4W.bat`
- `pip install --upgrade setuptools` [to avoid potential `ImportError: No module named pkg_resources`]
- `pip install mapproxy`
- `pip install pyproj` [to be on the safe side]
### Create a configuration
To create a new set of configuration files for MapProxy call:
```
mapproxy-util create -t base-config mymapproxy
```

This will create a mymapproxy directory with a minimal example configuration (`mapproxy.yaml` and `seed.yaml`) and two full example configuration files (`full_example.yaml` and `full_seed_example.yaml`).

Refer to the configuration documentation for more information. With the default configuration the cached data will be placed in the `cache_data` subdirectory.
###Start the test server
To start a test server:
```
cd mymapproxy
mapproxy-util serve-develop mapproxy.yaml
```
There is already a test layer configured that obtains data from the Omniscale OpenStreetMap WMS. Feel free to use this service for testing.

MapProxy comes with a demo service that lists all configured WMS and TMS layers. You can access that service at http://localhost:8080/demo/


