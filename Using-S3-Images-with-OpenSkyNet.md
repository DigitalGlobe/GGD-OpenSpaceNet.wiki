## Example OpenSkyNet Call with an S3 Image

```
AWS_ACCESS_KEY_ID=[AWS_ACCESS_KEY_ID] AWS_SECRET_ACCESS_KEY=[AWS_SECRET_ACCESS_KEY] \
   ./OpenSkyNet --image /vsis3/bucket/path/to/image.tif --gpu --model /path/to/model.gbdxm \
   --format shp --output foo.shp --outputLayerName foo --confidence .99 --stepSize 30 --pyramid
```

The file at `/vsis3/deepcore/tmp/national.tif` was uploaded for this example.  Additionally, `s3://deepcore/tmp/Model_11Apr16.gbdx` may be used as a model, but must be downloaded locally before use.

## Command Line Arguments Relevant for S3 Images

This command line arguments that are shown in [[Using-Local-Files-with-OpenSkyNet]] are also relevant here.

## Command line variables 

2 or more command line variables must be set and additional may be set to control S3 access (see: http://www.gdal.org/cpl__vsi_8h.html)

### VSI S3 Parameters
 - `AWS_SECRET_ACCESS_KEY`, `AWS_ACCESS_KEY_ID` (Required) define the access credentials
 - `AWS_SESSION_TOKEN` (Required for temporary credentials)
 - `AWS_REGION` (defaults to 'us-east-1')
 - `AWS_S3_ENDPOINT` (defaults to 's3.amazonaws.com')

### Additional HTTP Parameters
 - `GDAL_HTTP_PROXY`, `GDAL_HTTP_PROXYUSERPWD`, `GDAL_PROXY_AUTH` configuration options can be used to define a proxy server.