**All credit goes to Aleksey Vitebskiy for this solution**

1. Open the desired DGCS layer in QGIS. Use 3857 as your CRS for the DGCS layer you choose

2. Decide which area you want, if you want to select visually, we recommend creating a shapefile with the approximate bounding box you want, so you can then zoom to that shapefile layer as QGIS doesn't show any imagery at top level with DGCS

3. Once you know which area you want, right-click on the DGCS layer, select `save as`

4. Choose GTiff as your "Format", EPSG:4326, WGS 84 for "CRS", uncheck "Create VRT", enter a new bounding box if you want something smaller than the layer extent, calculate the "Resolution" using this formula `360/(2^zoom*256) x 360/(2^zoom*256)`

  Resolution example using zoom level 18:
Horizontal: 5.36441803E-6 Vertical:5.36441803E-6

5. Click OK. Qgis will seem to freeze, give it time and it will eventually unfreeze and create the image you need.
