Indoor location SDK works in the background and can be restarted automatically after the app has been killed by the user/system or on device boot. To turn on this feature call the following method on your `UbuduIndoorLocationManager` instance when initialising the SDK:

    /**
     * @param enable automatic service restart flag
     */
    public void setAutomaticServiceRestart(boolean enable) {
        implementationInstance.setAutomaticServiceRestart(enable);
    }

like:
    
    mIndoorLocationManager.setAutomaticServiceRestart(true);

The application's object implementing `UbuduIndoorLocationDelegate` must be initialised properly each time Indoor Location SDK is started. The app has to register a receiver with an intent filter for `ACTION_SERVICE_RESTARTED` action that is broadcasted by the SDK service on each restart. The receiver should be registered in the app's manifest file:

    <receiver android:name=".ubudu.UbuduServiceRestartedReceiver">
	<intent-filter>
	    <action android:name="ACTION_SERVICE_RESTARTED" />
        </intent-filter>
    </receiver>

where `UbuduServiceRestartedReceiver` is just an example class extending `android.content.BroadcastReceiver` that can look like the following:

	public class UbuduServiceRestartedReceiver extends BroadcastReceiver {
	
		private static final String TAG = "UbuduServiceRestartedReceiver";
	
		@Override
		public void onReceive(Context context, Intent intent) {
			// the delegate's instance should be created and then set in the Indoor Location SDK:
			UbuduIndoorLocationSDK mSdk = UbuduIndoorLocationSDK.getSharedInstance(context);
			MyIndoorLocationDelegate mIndoorLocationDelegate = new MyIndoorLocationDelegate();
			UbuduIndoorLocationManager mIndoorLocationManager = mSdk.getIndoorLocationManager();
			mIndoorLocationManager.setIndoorLocationDelegate(mIndoorLocationDelegate);
			// ...
		}
	}