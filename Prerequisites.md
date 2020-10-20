To start any work with Ant Media Mobile SDKs you need AntMedia Server in web, how to setup that server described in [Ant Media Documentation](https://github.com/ant-media/Ant-Media-Server/wiki)

if you have server on some domain address **we recommend valid ssl certificate on domain to start work**

```
domain-name.com:5080
```
Typical URLs to work in SDK:
```      
public const string SERVER_ADDRESS = "domain-name.com:5080";
public const string SERVER_URL = "ws://" + SERVER_ADDRESS + "/WebRTCAppEE/websocket";
public const string REST_URL = "https://" + SERVER_ADDRESS + "/WebRTCAppEE/rest/v2";
```

[Here you can find most usable links on server with description](https://github.com/ant-media/Ant-Media-Server/wiki/Sample-List)