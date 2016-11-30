There is an option to embed the applications data so no internet connection is needed at first launch of the app. This can be done by calling the following method in the `success()` callback of `UbuduResultListener` interface:

	mSdk.exportApplicationDataToExternalStorage();

After calling this method all the data files already fetched from the Ubudu Manager Platform are exported to the external storage of the device (sd card). The data is saved into `ubudu_indoor_location` directory. 

**NOTE**: To use this feature in your build you need to add the following permission in the  manifest:

	<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

Otherwise the SDK will not be able to write to external storage in which the indoor location application data files are exported. After you get all the files you need the permission and the `mSdk.exportApplicationDataToExternalStorage()` method call can be removed.

The whole folder with the map data files should be moved to your Android Studio project's assets directory:

![](https://github.com/Ubudu/Android-IndoorLocation-SDK/blob/master/docs_images/assets.png)

When the data files are in the right place they can be preloaded into the Ubudu Indoor Location SDK. To do this the other type of `setNamespace` method has to be used:

	mSdk.setNamespace("1843291458ae318c504ab93bbd2cdd68a2002cde", "ubudu_indoor_location", new UbuduResultListener() {
        @Override
        public void success() {
            printf("Application data loaded and ready.");
        }

        @Override
        public void error() {
            printf("Application data could not be loaded.");
        }
	);
	
The 2nd parameter of the method above is the String name of the folder that you placed in your app's assets folder.