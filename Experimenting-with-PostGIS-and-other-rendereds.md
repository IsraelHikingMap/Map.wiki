Following [issue 93 - Switch from Maperitive to Vector format ](../issues/93) here is a capture of related topic

## PostGIS
### Setup for Windows
The setup is based on the [Linux instructions](https://switch2osm.org/serving-tiles/manually-building-a-tile-server-14-04/).
1. Download and execute the [PostgreSQL installer](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads#windows)
2. Follow the instructions for [PostGIS installation](https://wiki.openstreetmap.org/wiki/PostGIS/Installation)
3. [osm2pgsql](https://github.com/openstreetmap/osm2pgsql/blob/master/docs/usage.md#command-line-usage): Unofficial builds are available from [AppVeyor](https://ci.appveyor.com/project/openstreetmap/osm2pgsql/history). The latest release is [0.92.0](https://ci.appveyor.com/api/projects/openstreetmap/osm2pgsql/artifacts/osm2pgsql_Release.zip?tag=0.92.0).    
   As administrator:
   1. Unzip the archive into `C:\Program Files (x86)`
   2. Run `mkdir C:\libs\share`
   3. Run `mklink /D C:\libs\share\osm2pgsql "C:\Program Files (x86)\osm2pgsql-bin"`
4. From the `Map` directory, populate the database with
   ```
   "C:\Program Files (x86)\osm2pgsql-bin\osm2pgsql.exe" --user postgres --slim --create --database gis Cache\Hebrew\israel-and-palestine-latest.osm.pbf
   ```

### Misc. Notes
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
   ![image](https://user-images.githubusercontent.com/1304610/32771477-77e40eee-c92b-11e7-8a3d-073763c694a8.png)
5. Data&rarr;Stores&rarr;[Add new store](http://localhost:8088/geoserver/web/wicket/bookmarkable/org.geoserver.web.data.store.NewDataPage)&rarr;PoatGIS for the osm2pgsql data    
   ![image](https://user-images.githubusercontent.com/1304610/32772278-12227408-c92e-11e7-877c-bba75d6d207e.png)

   with the appropriate PostGIS user and password:

   ![image](https://user-images.githubusercontent.com/1304610/32772430-8299a99a-c92e-11e7-9c8c-ee266b6a0aba.png)
   

### Misc. Notes
#### Fix for Java updates
Java executable is hard-coded into `startup.bat`. To avoid issues when Java is updated, use `"%JAVA_HOME%\bin\java.exe"` 
