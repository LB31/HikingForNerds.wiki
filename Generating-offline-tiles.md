## Guide to create offline tiles
Sideloading explained in [tobrun/flutter-mapbox-gl](https://github.com/tobrun/flutter-mapbox-gl) Repository. And look here for the [mapbox guide](https://docs.mapbox.com/help/troubleshooting/mobile-offline/) to create offline tiles.

Mapbox restricts maximum tile count of 6.000 tiles. Berlin already has around 18k tiles for zoom level up to 14 so for generating offline tiles a local or alternative tileserver is required.

### Host own vector tileserver
1. Follow the get started example on on [maptiler/tileserver-gl](https://github.com/maptiler/tileserver-gl) to install a tileserver which hosts vector tiles. 
2. Get mbtiles to host on the server. The number of sites that offer mbtiles to download is very limited. The only page we found offers free mbtiles from 2017 or paid up-to-date mbtiles. These mbtiles can be viewed at https://openmaptiles.org/ for different continents, contries, regions and subregions.
3. Generate offline database with mbgl-offline [guide by james ayvas](https://medium.com/@jamesayvaz/offline-maps-for-your-flutter-app-3ea64111b73c)

#### Build mapbox-gl-native
* git clone https://github.com/mapbox/mapbox-gl-native
* make offline
* uncomment -Werror flag if needed (so warnings will not be handled as errors)
* go into build/\<os\>/Debug/ and execute ./mbgl-offline --help for help

### Generate example offline database for germany (z [8-14])
Style is specified by tile server itself.

`./mbgl-offline --style http://localhost:8080/styles/klokantech-basic/style.json -o output.db --north=5.98865807458 --west=47.3024876979 --south=15.0169958839 --east=54.983104153 --minZoom=8 --maxZoom=14 --output mapcache.db`
 