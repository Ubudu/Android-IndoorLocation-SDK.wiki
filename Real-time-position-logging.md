**NOTE: At this moment this feature is available only in the v2.11.3-SNAPSHOT.**

This feature allows to define a position analytics `Logger` implementation to the Indoor Location SDK. This provides a way to process the user position logs in any desired way.

### Logger interface
 
```
public interface Logger {

    void log(PositionLog positionLog);

}
```

### Data model
`PositionLog` object is a data object containing all information about location of the user and the user itself. For convenience, the `toString()` method of `PositionLog` object returns a JSON String.

Sample `toString()` output:

```
{
	"app_namespace": "5c457c751d92a4c9d14284ec5aaeba25ed1fcb05",
	"device_info": {
		"model": "Samsung SM-G950F",
		"system_api_id": 24,
		"system_build_number": "NRD90M",
		"system_name": "Android",
		"system_version": "7.0"
	},
	"il_sdk_ver": "2.11.3 (122)",
	"lat": 52.201253,
	"lon": 21.025857,
	"map_uuid": "48b0e580e7ae01347dd42e1e1603bcb9",
	"origin": 0,
	"timestamp": "2017-07-17T11:47:31Z",
	"user_uuid": "609bcf4fb188eabf"
}
```

### Real-time logger

The SDK exposes a sample implementation of the `Logger` interface named `RealTimeLogger` that can be used as follows:

```
mIndoorLocationManager.setLogger(new RealTimeLogger(getApplicationContext()
    , "http://mydomain.com/logger_webservice"));
```

This `Logger` pushes each received `PositionLog` object to the specified API url given in the constructor.
If log cannot be send at the given moment in time it is persisted in the internal memory and will be sent later (an attempt to send persisted logs happens every 10 minutes).

### Custom logger

Please note that `RealTimeLogger` is just sample implementation available within the Indoor Location SDK API. The `Logger` interface allows the developer to implement any logic one might want, like:

```
mIndoorLocationManager.setLogger(new Logger() {
    @Override
    public void log(PositionLog positionLog) {
        // custom logic ...
    }
});
```