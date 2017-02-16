### Get SDK instance

To create an instance of the Indoor Location SDK use the following code: 

	UbuduIndoorLocationSDK mSdk = UbuduIndoorLocationSDK.getSharedInstance(getApplicationContext());

### Setting namespace

Next step is to set the application namespace (the visible uid String is just an example): 

	mSdk.setNamespace("1843291458ae318c504ab93bbd2cdd68a2002cde", new UbuduResultListener() {
        @Override
        public void success() {
            printf("Application data fetched and ready.");
        }

        @Override
        public void error() {
            printf("Application data could not be fetched due to a network error.");
        }
	);

After calling the above method all application's data will be automatically downloaded from the Ubudu Manager Platform and proper callback of the `UbuduResultListener` will be called when finished.

*Note!* In the public demo application available on this repository please add your namespace in the `com.ubudu.sampleapp.ubudu.UbuduManager` class in line 63.

### Getting the manager

The `UbuduIndoorLocationManager` is the object to be used for indoor location configuration and start/stop. Its singleton instance is available after `UbuduIndoorLocationSDK` initialization. 
	
	UbuduIndoorLocationManager mIndoorLocationManager = mSdk.getIndoorLocationManager();
	
### Delegate

Indoor Location SDK uses the delegate pattern to communicate with the application. Your delegate class must implement `com.ubudu.indoorlocation.UbuduIndoorLocationDelegate` interface which contains all the methods that must be handled by the application:

	public class MyIndoorLocationDelegate implements UbuduIndoorLocationDelegate{ ... }
	
The reference to the delegate object must be then set in the indoor location manager so the Indoor Location SDK can call its methods:

	mIndoorLocationManager.setIndoorLocationDelegate(mIndoorLocationDelegate);
	
### Start/Stopping the SDK
From this point the SDK can start its work. To start the positioning manager's `start()` method has to be called:

	mIndoorLocationManager.start(new UbuduStartCallback() {
	
                @Override
                public void success() {
                    // SDK started
                }

                @Override
                public void failure() {
                    // SDK start failure
                }

                @Override
                public void restartedAfterContentAutoUpdated() {
                    // SDK restarted after remote data auto-update
                }
                
            });
            	
`success()` callback is called when Indoor Location has been started successfully. Location events will be automatically passed to proper the delegate's methods. 

`failure()` callback is called when Indoor Location could not be started because of the network connection problems or corrupted map json file. 

`restartedAfterContentAutoUpdated()` is called after each content auto update. SDK checks for indoor location application updates periodically (once per day and each application restart).

If SDK should be stopped at some point please call the `stop()` method: 

	mIndoorLocationManager.stop();
	
This stops the bluetooth monitoring related to Ubudu Indoor Location.

After SDK is started the `com.ubudu.indoorlocation.UbuduIndoorLocationDelegate` implementation methods are called automatically.