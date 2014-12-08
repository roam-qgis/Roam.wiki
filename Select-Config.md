Select config is a advanced section you can add to the `project.config` file, no UI as yet, to control how the select layers behave and what tools you can use.

A select layer config entry looks like this

```
selectlayerconfig:
  {layer name}:
    {properties}
```

`{layer name}` must match a active select layer name

### Setting active tools

You can control the tools that are available for a given layer with the following config. 
```
selectlayerconfig:
  pipes:
    tools:
    - delete
    - edit_attributes
    - edit_geom
    - capture
```

* `edit_attribute` enable edit attribute support
* `edit_geom` enable edit geometry support
* `capture` enable capture support

### Info 1 and Info 2

**Note:** Info1 and Info2 queries are only supported currently on SQL Server and SQLite based layers

A info query can be defined for a layer in order to control the output of the info data.  You can also add related info about a feature using the info2 query.  Info2 queries will generate a new info block for each row in the return result.

An example info1 and info2 query block is:

```
selectlayerconfig:
  Pipes:
    info1:
      query: SELECT pipe_no, photo, up_pit_no, type, dn_pit_no, length, dia_width, height, material, design_co,
        condition, new_commen, date_inspe FROM Pipes WHERE ogr_fid = :mapkey
      type: sql
    info2:
      caption: Pit Info
      query: SELECT pit_no, type, date_inspe FROM Pits
        WHERE pit_no = :up_pit_no OR pit_no = :dn_pit_no
      type: sql
```

`:mapkey` will equal the feature id (`QgsFeature.id()`) for the selected feature you can use this to look up the related information in the database.

As of `2.3.1` the attribute table of the selected feature is also passed in and can be used via the `:{fieldname}` convention e.g `:dn_pit_no` will be replaced with the value of that field when run.  This can allow for sub queries without using a join.

The connection to the database (sql server or sqlite) is taken from the `Pipes` layer in the QGIS project.  You can supply a `connection: {layername}` to take the value from another layer if needed e.g shapefile base file looking up pipe info in a different file.

```
selectlayerconfig:
  Pipes:
    info1:
      connection: PipeInfo
      query: SELECT pipe_no, photo, up_pit_no, type, dn_pit_no, length, dia_width, height, material, design_co,
        condition, new_commen, date_inspe FROM Pipes WHERE ogr_fid = :mapkey
```
