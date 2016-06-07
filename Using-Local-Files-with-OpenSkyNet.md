## Example OpenSkyNet Call with a Local Image

```./OpenSkyNet --image /path/to/image.tif --gpu --model /path/to/model.gbdxm --format shp --output foo.shp --outputLayerName foo --confidence .99 --stepSize 30 --pyramid```

## Command Line Arguments Relevant for Local Image

* ```image``` Path to the image on which to perform feature detection. The image should be geo-registered. If the image is not geo-registered, the ```bbox``` argument can be used to specify the image extents.
* ```stepSize``` Sliding window step size. If this argument is not specified, the image will be classified as a whole.
* ```pyramid``` Pyramid down to the model window size scaling down by a factor of 2 for each level. Note that this doesn't necessarily increase recall and makes detection significantly slow. Only relevant if ```stepSize``` argument is present.
* ```bbox```​ If present, OSN will try to accommodate it by intersecting ```bbox``` with the image extents. If they don't intersect, and error will be shown. If the input image is not geo-registered, the ​```bbox```​ argument is required and becomes the stated image bounding box.

## Ignored Arguments

* ```windowSize```​ argument is ignored because we can get that from the GBDXM file
* ```api, startCol, startRow, columnSpan, zoom, rowSpan,```​ and ​```numConcurrentDownloads``` arguments are ignored as well because they're not relevant to local file.
