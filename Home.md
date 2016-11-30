# Android-IndoorLocation-SDK - version 2.6.4

For information on pricing, features, examples and our fantastic iBeacon compatible beacons please check our web-site
[http://www.ubudu.com](http://www.ubudu.com). It is totally free to develop with Ubudu SDKs and we only charge usage... above a certain threshold.

Indoor location provides a solution for mobile devices to estimate their position within an indoor venue. The position is computed in real time and then referenced to the map of the venue. The computation is based on the signal broadcasts received from beacons placed inside the venue as well as on the device's motion measured by available sensors.

#### Preparing Indoor Location application in the Ubudu Manager Platform

To start using Indoor Location SDK in the mobile app an Ubudu Application must be first defined in the [Manager Platform](http://manager.ubudu.com). To create an Indoor Location application please do the following:
   
-   open the `details` of one of the available venues in `Venues & indoor maps ` section or create a new venue and go to its `details` after creating it,

-	click on the blue `Maps` button to go to the chosen venue's map section,

-   click `Add` butoon to start creating new map,

-	configure and save all the map's information according to the map creation tool. For more details please read the following articles:
	-	[Setup indoor map](http://community.ubudu.com/help/kb/indoor-location/setup-indoor-map)
	-	[Geo-referencing indoor map/floor](http://community.ubudu.com/help/kb/indoor-location/geo-referencing-indoor-mapfloor)
	
- 	when your maps are ready go to the `Applications` section,

-	choose one of the applications and edit it,

-	go to the bottom of the edit page till you see `Indoor Location venues` section where you can add available venues to your application,

-	press `Update Application` button to save your changes.


Once the application is ready its namespace uid has to be set in the SDK so it can fetch all data and start indoor positioning.