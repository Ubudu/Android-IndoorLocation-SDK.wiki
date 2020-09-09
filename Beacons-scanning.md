It is possible to customize Bluetooth LE scanning settings by using the following methods of `UbuduIndoorLocationManager`:

```
    /**
     * Minimum detection distance for a beacon to be taken into account in position calculations
     * @param meters threshold in meters
     */
    public void setAccuracyThreshold(int meters);

    /**
     * Minimum detection signal strength (RSSI) for a beacon to be
     * taken into account in position calculations
     * @param rssi threshold in dBm
     */
    public void setRssiThreshold(int rssi);

    public void setForegroundScanPeriod(long periodMillis);

    public void setForegroundBetweenScanPeriod(long periodMillis);

    public void setBackgroundScanPeriod(long periodMillis);

    public void setBackgroundBetweenScanPeriod(long periodMillis);
```

### Scanning in the background on Android O and higher:

In order to make SDK keep calculating positions when app is in background for longer period of time it is possible to activate foreground service for maintaining the scanner:

```
mIndoorLocationManager.setBackgroundOperationEnabled(true, foregroundServiceNotification);
```

It is mandatory to call this before calling `mIndoorLocationManager.start(mUbuduStartCallback)` method.

It is important to remember to ask the user for proper location permissions:

```
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    permissions = new String[] {Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.FOREGROUND_SERVICE, Manifest.permission.ACCESS_BACKGROUND_LOCATION};
} else {
    permissions = new String[] {Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.FOREGROUND_SERVICE};
}
this.requestPermissions(permissions, REQUEST_CODE_LOCATION_PERMISSION);
```
