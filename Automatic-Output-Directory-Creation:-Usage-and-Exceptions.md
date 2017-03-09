OSN can automatically create an output directory for you. For example if you want the output of OSN to go into a results folder, but that results folder doesn't exist, you can simply use `--output results/detection.shp` and it will create it for you.

You can specify multiple directories as well, i.e. `results/airplane/detection.shp` and it will automatically create every directory you specify.

Outputs with the following prefixes will be treated as virtual files by GDAL and a directory structure will not be created:

* `/vsi` - which is used for virtual files
* `PG:` - which is used for PostgreSQL / PostGIS databases
* `EG:` - which is used for ElasticSearch databases