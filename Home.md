Welcome to the MapZipcodeBoundaryColored wiki!

Important Links:-
1. https://nominatim.openstreetmap.org/
2. http://polygons.openstreetmap.fr/index.py
3. http://geojson.io/#map=2/20.0/0.0

Use link 1 to obtain coordinates of any place, copy osm number & paste it into link 2, which providess a GeoJson file.
Link 3 is a useful tool similar to https://jsoneditoronline.org/

Also, refer this link https://en.wikipedia.org/wiki/GeoJSON ,to understand GeoJson structure
Official android documentation https://developers.google.com/maps/documentation/android-sdk/utility/geojson
=======================================================================================================================

Important note/lesson:-
It is not required to parse through  GeoJson like ordinary Json using "for-loop", instead use
for (GeoJsonFeature feature : layer.getFeatures()) {
  // do something to the feature
}
The above code is used to parse the GeoJson file structure.
