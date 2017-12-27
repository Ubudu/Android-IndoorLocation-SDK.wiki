It is possible to customise Bluetooth LE scanning settings by using the following methods of `UbuduIndoorLocationManager`:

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

    /**
     * Sets the periods of bluetooth scanning according to give ScanningStrategy instance
     *
     * @param strategy bluetooth scanning strategy
     */
    public void setBeaconScanningStrategy(ScanningStrategy strategy);
```