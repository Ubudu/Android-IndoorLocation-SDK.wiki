Ubudu manager platform allows to create multiple maps for single venue and enumerate them as separate floor levels. Indoor Location SDK handles this fact and performs an automatic floor switching depending on uBeacon devices detected by the mobile device. Accurately installed beacons allows to achieve very responsive floor switching. Nothing has to be called in the mobile app's code, floor switching is a default feature of the SDK.

The approach to floor switching is to observe all beacons related to the currently active Ubudu application. After each BLE scan cycle the decision what floor should be used is made based on highest RSSI beacons.

The general rules of floor switching are:
1. if only 1 beacon is visible , its floor is picked and switched to be used.
2. If more than 3 beacons are visible then minimum 3 beacons from other map must be stronger in order to switch to this map.
3. If up to 3 beacons are visible then at 2 from other map must be stronger in order to switch the this map.

### Transition zones mode

For tricky areas, where because of environmental setup floor switching may be not reliable, there is a solution based on using special transition zones. In this mode the floor is not switched to another if last location of the device is not within a transition zone. These special zones are definable as any regular zones in the web map editor but to become a transition zone it must contain a tag `transition`. 

<p align="center"><img src="https://github.com/Ubudu/Android-IndoorLocation-SDK/blob/master/docs_images/floor_transition_zones.png" width="600px"></p>

On the mobile side the following method must be called to enable transition zones floor switching mode:

    mIndoorLocationManager.setTransitionZonesFloorSwitchingEnabled(true);

Because of the Bluetooth signal noisy behaviour and also installation being not always perfect the SDK will eventually allow floor switching, without last location being within transition zones, if the uBeacon signals point to do so for significant amount of time in a row (15 scan cycles, meaning around 15 seconds). This ensures that mobile app will never get stuck.