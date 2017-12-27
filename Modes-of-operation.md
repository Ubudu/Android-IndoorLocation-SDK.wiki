Indoor Location SDK can work in 3 modes of operation:

1. `STABLE` mode
This mode is the default one. This mode is intended to work best in venues with sparse grid of beacons, where distances between beacons are more than 10 meters.

2. `BLE_CORRECTIVE` mode
This mode is intended to work best in venues with dense grid of beacons. Beacons are cached less so rapid changes of RSSI are more respected and allow the position to change faster.

3. `ATTRACTOR` mode
In this mode the position points are limited only to the closest navigable point of each beacon. The position will be updated only if strongest detected beacon is stronger from the second strongest beacon by a fixed number of dBm. The following `UbuduIndoorLocationManager` class methods are dedicated to control the ATTRACTOR mode behaviour:

    ```
    /**
     * Beacon must be strongest on the list but also stronger enough from the second strongest
     * beacon for its position to become the new position update.
     * @param rssiDifference the desired overhead of the strongest beacon
     */
    public void setAttractorRssiDifferenceThreshold(int rssiDifference);

    /**
     * Number of checks of the rssi difference between strongest beacon and second strongest beacon
     * before accepting the new position
     * @param attractorChecksCount
     */
    public void setAttractorChecks(int attractorChecksCount);
    ```

To change mode of operation the following method of the `UbuduIndoorLocationManager` class should be used:

```
    /**
     * Mode of operation setter. The following modes are available:
     * Configuration.MODE_STABLE, Configuration.MODE_BLE_CORRECTIVE, Configuration.MODE_ATTRACTOR.
     * @param mode mode
     */
    public void setModeOfOperation(int mode);
```

Note: Mode of operation can be changed any time without any need to restart the SDK. Thanks to that this feature can be used e.g. to switch to best mode after entering some specific zones (defined in Ubudu manager platform) of the venue etc.