This feature allows to define a position analytics `Logger` implementation to the Indoor Location SDK. This provides a way to process the user position logs in any desired way. The `Logger` base class allows the developer to define any logic one might want.

#### Logger base class
```
public class Logger {

    public void log(PositionLog positionLog) {
    }

    public void start() {
    }

    public void stop() {
    }

}
```
#### Example
```
mIndoorLocationManager.setLogger(new Logger() {
    @Override
    public void log(PositionLog positionLog) {
        // my custom logic ...
    }

    @Override
    public void start() {
        // do something to start logger
    }

    // let's assume it is not needed to do anything to stop
    // this logger implementation so i do not 
    // override `stop()` method at all
});
```

The `Logger` base class is what Indoor Location SDK accepts in its `setLogger(Logger logger)` method.
For now the base class defines 3 methods that are used inside the IL SDK to "control" the logger. It was decided to use a base class pattern and not interface just so the developer does not have to override all the methods if he does not want to.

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
        "zones": [60837, 60838],
	"map_uuid": "48b0e580e7ae01347dd42e1e1603bcb9",
	"origin": 0,
	"timestamp": "2017-07-17T11:47:31Z",
	"user_uuid": "609bcf4fb188eabf"
}
```

### Real-time logger

The IL SDK exposes an extension of the `Logger` base class named `RealTimeLogger` that can be used as follows:

```
mIndoorLocationManager.setLogger(
    new RealTimeLogger("http://mydomain.com/logger_web_socket_server"));
```

`RealTimeLogger` attempts to send each received `PositionLog` json String object to the web socket which URL has to be specified in the logger's constructor. The implementation of the network communication is based on a standard web socket.

#### Sample node.js web socket server

This sample node.js web socket server can be used to quickly valid the `RealTimeLogger` proper operation. It uses `websocket` version `1.0.24` (https://www.npmjs.com/package/websocket).

```
var WebSocketServer = require('websocket').server;

var wsServer = new WebSocketServer({
    httpServer: server,
    autoAcceptConnections: false
});

wsServer.on('request', function(request) {   
    var connection = request.accept('', request.origin);
    console.log((new Date()) + ' Connection accepted.');
    connection.on('message', function(message) {
        if (message.type === 'utf8') {
            console.log('Position log: ' + message.utf8Data);
            connection.sendUTF(message.utf8Data);
        }
    });
    connection.on('close', function(reasonCode, description) {
        console.log((new Date()) + ' RealTimeLogger ' + connection.remoteAddress + ' disconnected.');
    });
});
```

![](https://github.com/Ubudu/Android-IndoorLocation-SDK/raw/master/docs_images/realtimelogger.png) 

#### Traject: Real time positions server and visualiser

There is a tool developed by Ubudu that allows you to track positions from Indoor Location SDK in real time:
[http://traject.ubudu.com](http://traject.ubudu.com) .

![](https://github.com/Ubudu/Android-IndoorLocation-SDK/raw/master/docs_images/traject.png) 