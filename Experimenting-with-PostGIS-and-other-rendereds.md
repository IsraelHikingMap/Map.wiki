Following [issue 93 - Switch from Maperitive to Vector format ](../issues/93) here is a capture of related topic

== Setup Windows ==
1. Install PostgreSQL server
2. Follow the instructions for [PostGIS installation](https://wiki.openstreetmap.org/wiki/PostGIS/Installation)
3. osm2pgsql: Unoffical builds are available from [AppVeyor](https://ci.appveyor.com/project/openstreetmap/osm2pgsql/history). The latest release is [0.92.0](https://ci.appveyor.com/api/projects/openstreetmap/osm2pgsql/artifacts/osm2pgsql_Release.zip?tag=0.92.0).    
   As administrator:
   1. Unzip the archive into `C:\Program Files (x86)`
   2. Run `rename "C:\Program Files (x86)\osm2pgsql-bin" osm2pgsql`
   3. Run `mkdir C:\libs\share`
   4. Run `mklink /D C:\libs\share\osm2pgsql "C:\Program Files (x86)\osm2pgsql"`
4. Populate the database with
   ```
   "C:\Program Files (x86)\osm2pgsql\osm2pgsql.exe" --user postgres --slim --create --database gis Cache\Hebrew\israel-and-palestine-latest.osm.pbf
   ```