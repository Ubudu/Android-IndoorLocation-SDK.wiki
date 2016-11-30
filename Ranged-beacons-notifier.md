### Ranged beacons notifier

It is possible to receive updates related to the beacons that are being ranged by the device. The returned beacons list will contain only the beacons that have been positioned on the map during its creation in the [Manager Platform](http://manager.ubudu.com).
The `UbuduBeacon` object contains complete information about the beacon like:

- `proximity uuid`, `major`, `minor` identifiers,
- cartesian and geographical (only if the map has been properly georeferenced in the [Manager Platform](http://manager.ubudu.com)) coordinates,
- latest `rssi` value, 
- estimated distance to the beacon,
- Bluetooth device name, mac address,
- calibration tx power (power received 1 meter from the beacon with iPhone 5).

To register for ranged beacons updates use the following code:

    mIndoorLocationManager.setRangedBeaconsNotifier(new UbuduRangedBeaconsNotifier() {
        @Override
        public void didRangeBeacons(List<UbuduBeacon> rangedBeacons) {
            // implement your logic here...
        }
    });