Ubudu manager platform allows to create multiple maps for single venue and enumerate them as separate floor levels. Indoor Location SDK handles this fact and performs an automatic floor switching depending on uBeacon devices detected by the mobile device. Accurately installed beacons allows to achieve very responsive floor switching.

For tricky areas, where because of environmental setup floor switching may be not reliable, there is a solution based on using special transition zones. These zones are definable as any regular zones in the web map editor but to become a transition zone it must contain a tag `transition`. On the mobile side the following method must be called to enable transition zones floor switching mode:

    mIndoorLocationManager.setTransitionZonesFloorSwitchingEnabled(true);

Then floor switching will only happen if last user location was within any transition zone defined for current map. Otherwise floor will remain the same.

Because of the Bluetooth signal noisy behaviour and also installation being not always perfect the SDK will eventually allow floor switching, without last location being within transition zones, if the uBeacon signals point to do so for significant amount of time in a row.