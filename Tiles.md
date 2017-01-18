Ubudu Indoor Location servers provide tiles support for displaying the map configured in the [Manager Platform](http://manager.ubudu.com). To get the current map's tiles base url call the following method:

	mIndoorLocationManager.map().getTilesBaseUrl();
	
The url's template is as follows:

	https://imagesd.ubudu.com/u_maps_tiles/{MAP_CUSTOM_ID}/{TILES_UUID}/{z}/{x}/{y}.png

This is the tiles URL in a standard format that is supported e.g. by Google Maps API. For more details please see [this](https://developers.google.com/android/reference/com/google/android/gms/maps/model/TileOverlay).

The map tiles base url is printed out above every floor map on the [Manager Platform's](http://manager.ubudu.com) map editor (see screenshot below):

![](https://github.com/Ubudu/Android-IndoorLocation-SDK/blob/master/docs_images/tiles_url.png)

#### Original map overlay image file

The image that has been used to create a map in the [Manager Platform](http://manager.ubudu.com) can be retrieved in the mobile app e.g. for display purposes. It is possible to get an `java.io.InputStream` object with the map image:

	InputStream mapOverlayImageInputStream = mIndoorLocationManager.getCurrentMapOverlayInputStream();