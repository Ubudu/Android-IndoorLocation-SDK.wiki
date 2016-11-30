The SDK uses built in motion and magnetic field sensors to calculate the compass bearing. To receive bearing updates in the mobile application an `UbuduCompassListener` has to be used:

	mIndoorLocationManager.setCompassListener(new UbuduCompassListener() {
		@Override
		public void azimuthUpdated(float azimuth) {
			// ...
		}
	});
	
Note: The magnetic sensor available in Android devices is not always accurate and demands simple calibration that can be done when the app is running:

1. Tilt your phone forward and back,
2. Move it side to side,
3. And then tilt left and right,
4. You may need to repeat the steps until your compass is calibrated.

	![](https://github.com/Ubudu/Android-IndoorLocation-SDK/blob/master/docs_images/compass_calibration.gif)
	
	Image and instructions come from [support.google.com](https://support.google.com/gmm/answer/6145351?hl=en).