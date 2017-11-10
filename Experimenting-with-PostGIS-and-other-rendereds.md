Following [issue 93 - Switch from Maperitive to Vector format ](../issues/93) here is a capture of related topic

## Setup for Windows
The setup is based on the [Linux instructions](https://switch2osm.org/serving-tiles/manually-building-a-tile-server-14-04/).
1. Download and execute the [PostgreSQL installer](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads#windows)
2. Follow the instructions for [PostGIS installation](https://wiki.openstreetmap.org/wiki/PostGIS/Installation)
3. osm2pgsql: Unofficial builds are available from [AppVeyor](https://ci.appveyor.com/project/openstreetmap/osm2pgsql/history). The latest release is [0.92.0](https://ci.appveyor.com/api/projects/openstreetmap/osm2pgsql/artifacts/osm2pgsql_Release.zip?tag=0.92.0).    
   As administrator:
   1. Unzip the archive into `C:\Program Files (x86)`
   2. Run `rename "C:\Program Files (x86)\osm2pgsql-bin" osm2pgsql`
   3. Run `mkdir C:\libs\share`
   4. Run `mklink /D C:\libs\share\osm2pgsql "C:\Program Files (x86)\osm2pgsql"`
4. Populate the database with
   ```
   "C:\Program Files (x86)\osm2pgsql\osm2pgsql.exe" --user postgres --slim --create --database gis Cache\Hebrew\israel-and-palestine-latest.osm.pbf
   ```

## Misc. Notes
### pgql Code Page Warning
Run `chcp 1252` to avoid
```
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
```