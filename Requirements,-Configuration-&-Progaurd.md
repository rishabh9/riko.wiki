## Requirements
#### Minimum JDK required - JDK 9
Riko uses the Java 9's *Flow API* to push all WebSocket messages onto interested subscribers. Hence, the minimum requirement on JDK 9.

## Configuration

You can configure the library through the following system properties:

|System property|Description|Default value|
|:---:|:---:|:---:|
|`riko.read.timeout`|Number of seconds for read to timeout|10|
|`riko.write.timeout`|Number of seconds for write to timeout|10|
|`riko.connect.timeout`|Number of seconds for connect to timeout|10|
|`riko.server.url`|The API URL to use|`api.upstox.com`|
|`riko.server.port`|The port to use|`80` or `443` based on the scheme specified|
|`riko.server.scheme`|The scheme to use|`https`|
|`riko.ws.server.url`|The URL to use for websocket|`ws-api.upstox.com`|
|`riko.ws.server.port`|The port to use for websocket|`80` or `443` based on the scheme specified|
|`riko.ws.server.scheme`|The scheme to use|`https`|
|`riko.ws.reconnect`|Retry websocket connection on failure|`true`|

#### Example
Using the system property, you can point the Riko library to connect to the staging environment instead of the default production environment. _Please note, the staging environment works on the live market, so all the orders placed by the users will actually be placed on the live market. Also, the staging environment may not be available always. See this [link](https://upstox.com/forum/topic/1921/restriction-on-usage-of-upstox-api)_.

```
java -Driko.server.url=staging-api.upstox.com -Driko.ws.server.url=staging-ws-api.upstox.com -jar myApp.jar
```

## Progaurd

Riko is built using [Retrofit](http://square.github.io/retrofit/), 
and Retrofit internally uses [OkHttp](https://github.com/square/okhttp) 
and [Okio](https://github.com/square/okio).
Please refer their respective documentation for Progaurd configurations:

- [Retrofit](https://github.com/square/retrofit#proguard)
- [OkHttp](https://github.com/square/okhttp#proguard)
- [Okio](https://github.com/square/okio#proguard)