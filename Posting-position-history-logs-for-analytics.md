Ubudu platform provides analytics services based on the history of the users indoor positions in the venue. To turn on position history logging the following API method has to be called:

    mIndoorLocationManager.setLoggingPositionsForAnalyticsEnabled(true)


**NOTE:** Since version [2.12.0](https://github.com/Ubudu/Android-IndoorLocation-SDK/releases/tag/v2.12.0) the `android.permission.BOOT_COMPLETED` is not present in the SDK's manifest. This means that the mobile app that integrates the SDK will not be silently launched in the background after mobile device is rebooted to check/post any remaining analytic data to Ubudu cloud. 
If developer wants to have this feature the permission must be added to the manifest on the application level.