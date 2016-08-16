OSN can automatically create an output directory for you. For example if you want the output of OSN to go into a results folder, but that results folder doesn't exist, you can simply use `--output results/detection.shp` and it will create it for you.

You can specify multiple directories as well, i.e. `results/airplane/detection.shp` and it will automatically create every directory you specify.

There are exceptions to this feature. You can't use the following for output directories:
Anything starting with:

`/vsi`
 
`PG:`

`EG:`

VSI - is used specifically for virtual files

PG: - is used specifically for Remote Databases

ES: - is used specifically for Elastic Searching