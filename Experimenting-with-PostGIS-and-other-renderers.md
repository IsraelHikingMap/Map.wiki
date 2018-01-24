Following [issue 93 - Switch from Maperitive to Vector format ](../issues/93) here is a capture of related topic

## osm2pgsql
### Setup for Windows
The setup is based on the [Linux instructions](https://switch2osm.org/serving-tiles/manually-building-a-tile-server-14-04/).
1. Download and execute the [PostgreSQL installer](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads#windows)
2. Follow the instructions for [creating a database](https://wiki.openstreetmap.org/wiki/PostGIS/Installation#Windows_2) and (activating PostGIS)[https://wiki.openstreetmap.org/wiki/PostGIS/Installation#Activate_PostGIS]
3. run `bin\psql -U postgres -c "\password gisuser"` in the Postgres installation directory and add a password for the `gisuser` account.
4. Edit `"%USERPROFILE%"\AppData\Roaming\postgresql\pgpass.conf` and enter the postgress and gisuser passwords

   ```
   localhost:5432:*:postgres:replace_with_postgres_password
   localhost:5432:*:gisuser:replace_with_gisuser_password
   ```

4. [osm2pgsql](https://github.com/openstreetmap/osm2pgsql/blob/master/docs/usage.md#command-line-usage): Unofficial builds are available from [AppVeyor](https://ci.appveyor.com/project/openstreetmap/osm2pgsql/history). The latest release is [0.92.0](https://ci.appveyor.com/api/projects/openstreetmap/osm2pgsql/artifacts/osm2pgsql_Release.zip?tag=0.92.0).    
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

## GeoServer
Geoserver is a Java-based solution serving raster and vector geo data.

### Setup for Windows
1. Download and install the [**Stable** release](http://geoserver.org/download/)
2. Run`"%GEOSERVER_HOME%"\bin\startup.bat` and wait for the message
   ```
   ...:INFO:oejs.ServerConnector:main: Started ServerConnector@4822d7a1{HTTP/1.1}{0.0.0.0:8088}
   ...:INFO:oejs.Server:main: Started @...ms
   ```

3. Open http://localhost:8088/geoserver/web and login as admin
4. Data&rarr;Workspaces&rarr;[Add new workspace](http://localhost:8088/geoserver/web/wicket/bookmarkable/org.geoserver.web.data.workspace.WorkspaceNewPage) named "osm" and make it the default.    

   |Field|Contents|
   |---|---|
   |Name|osm|
   |Namespace|http://openstreetmap.org|
   |Default workspace|_yes_|
5. Data&rarr;Stores&rarr;[Add new store](http://localhost:8088/geoserver/web/wicket/bookmarkable/org.geoserver.web.data.store.NewDataPage)&rarr;PoatGIS for the osm2pgsql data

   |Field|Contents|
   |---|---|
   |Data source name|osm2pgsql|
   |Description|OSM data imported with osm2pgsql|
   |Database|gis|
   |User|gisuser|
   |Password|_The gisuser password_|
6. Data&rarr;Layers&rarr;[Add a new layer](http://localhost:8088/geoserver/web/wicket/bookmarkable/org.geoserver.web.data.layer.NewLayerPage)&rarr; Add layer from: `osm:osm2pgsl`. For of the layers: planet_osm_line, planet_osm_point, planet_osm_polygon, and planet_osm_roads:
   1. Click `Publish`    
   2. Under **Bounding Boxes** click `Compute from data` for the Native Bounding Box and then click `Compute from native bounds` for the Lat/Lon Bounding Box.
   3. Click `Save`

### Misc. Notes
#### Fix for Java updates
Java executable is hard-coded into `startup.bat`. To avoid issues when Java is updated, use `"%JAVA_HOME%\bin\java.exe"` 
