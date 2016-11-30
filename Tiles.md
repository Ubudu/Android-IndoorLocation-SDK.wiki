Ubudu Indoor Location servers provide tiles support for displaying the map configured in the [Manager Platform](http://manager.ubudu.com). To get the current map's tiles base url call the following method:

	mIndoorLocationManager.map().getTilesBaseUrl()
	
The url's template is as follows:

	https://imagesd.ubudu.com/u_maps_tiles/{MAP_UUID}/{z}/{x}/{y}.png

This is the tiles URL in a standard format that is supported e.g. by Google Maps API. For more details please see [this](https://developers.google.com/android/reference/com/google/android/gms/maps/model/TileOverlay).