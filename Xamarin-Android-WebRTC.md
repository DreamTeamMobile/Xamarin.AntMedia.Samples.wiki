WebRTC Native Android SDK lets developers build their own native WebRTC applications that with just some clicks. WebRTC Android SDK has built-in functions such as publishing to Ant Media Server for one-to-many streaming, playing a stream in Ant Media Server and lastly P2P communication by using Ant Media Server as a signaling server. Anyway, no need to say too many things let's make our hands dirty.

WebRTC Native Android SDK and it's nuget package with bindings to Xamarin a free to use for [Ant Media Server Enterprise](https://antmedia.io) users.

In this wiki, we're going to cover the following topics.

* [Develop a WebRTC Android app](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/wiki/Xamarin-Android-WebRTC-Tutorial)
  * How to Publish
  * How to Play
  * How to use DataChannel
* [Run the Sample WebRTC Android app](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/tree/main/DT.WebRTC.Droid)
  * Publish Stream from your iPhone
  * Play Stream on your iPhone
  * P2P Communication with your iPhone

### Main Sources

* [Sample app](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/tree/main/DT.WebRTC.Droid)

* nuget package [DT.Xamarin.AntMedia.WebRTC.Android](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Android/) [![NuGet Package](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.Android)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Android/)


### How to use nuget

* add nuget package [DT.Xamarin.AntMedia.WebRTC.Android](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Android/) [![NuGet Package](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.Android)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Android/)
<br>no additional steps required to init that package, all namespaces are equal to original framework

* to Create an Android app then you can use 
  * our [Step by Step Xamarin Tutorial](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/wiki/Xamarin-Android-WebRTC-Tutorial)
  * [Ant Media Android Sample documentation](https://github.com/ant-media/Ant-Media-Server/wiki/WebRTC-Android-SDK-Documentation)

### What in [Sample app](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/tree/main/DT.WebRTC.Droid)

Simple copy of AntMedia sample app with all basic video call functions:

* Start/Stop Publishing WebRTC stream
* Start/Stop Playing WebRTC stream
* Init to preview from camera before start publishing
* Mute audio
* Mute video
* Switch camera

[I Want to Run Sample app!](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/tree/main/DT.WebRTC.Droid)
