![](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/raw/main/AntMedia-Banner.jpg)
# [Ant Media](https://antmedia.io/) Server Mobile SDK Xamarin Bindings
All information about Ant Media Server available on [Ant Media wiki here](https://github.com/ant-media/Ant-Media-Server/wiki)
We are an independent team and we are not related to Ant Media, we just like do Xamarin bindings to different native frameworks.

In this documentation we will describe Ant Media **iOS & Android WebRTC SDK** for which we made Xamarin Bindings

* WebRTC for Xamarin Android [![NuGet Package](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.Android)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Android/)
<br>this is a full binding on native Android Ant Media Free WebRTC SDK, same namespaces so you can use [Ant Media documentation](https://github.com/ant-media/Ant-Media-Server/wiki/WebRTC-Android-SDK-Documentation) for that nuget

* WebRTC for Xamarin iOS [![NuGet Package](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.iOS)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.iOS/)
<br>this is a full binding on native iOS Ant Media Free WebRTC SDK, same namespaces so you can use [Ant Media documentation](https://github.com/ant-media/Ant-Media-Server/wiki/WebRTC-iOS-SDK-Guide) for that nuget

* WebRTC for Xamarin Forms [![NuGet Package](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.Forms)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Forms/)
<br>this is more complicated, we make forms package which have theis own classes and special for Forms usage, visit [our wiki](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/wiki/Xamarin-Forms-WebRTC) for details

Main Things
* [Prerequisites](Prerequisites)
  * [Test Web Apps on Server](Sample-List)
* [Xamarin Android WebRTC](Xamarin-Android-WebRTC) [![NuGet Badge](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.Android)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Android/)
  * [Tutorial](Xamarin-Android-WebRTC-Tutorial)
  * [Sample App](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/tree/main/DT.WebRTC.Droid)
* [Xamarin iOS WebRTC](Xamarin-iOS-WebRTC) [![NuGet Badge](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.iOS)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.iOS/)
  * [Tutorial](Xamarin-iOS-WebRTC-Tutorial)
  * [Sample App](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/tree/main/DT.WebRTC.Forms.iOS)
* [Xamarin Forms WebRTC](Xamarin-Forms-WebRTC) [![NuGet Badge](https://buildstats.info/nuget/DT.Xamarin.AntMedia.WebRTC.Forms)](https://www.nuget.org/packages/DT.Xamarin.AntMedia.WebRTC.Forms/)
  * [Tutorial](Xamarin-Forms-WebRTC-Tutorial)
    * [Core](Xamarin-Forms-WebRTC-Tutorial-Core)
    * [Android](Xamarin-Forms-WebRTC-Tutorial-Android)
    * [iOS](Xamarin-Forms-WebRTC-Tutorial-iOS)
  * [Sample App](https://github.com/DreamTeamMobile/Xamarin.AntMedia.Samples/tree/main/DT.WebRTC.Forms)
  * [Classes description](Xamarin-Forms-WebRTC-Classes)
    * [AntWebRTCView](AntWebRTCView)
    * [AntManager](AntManager)
  * [Modes for control](Modes)

## What is [Ant Media Server](https://github.com/ant-media/Ant-Media-Server/wiki)
Ant Media Server is a software that can stream live and VoD streams. It supports scalable, ultra low latency (0.5 seconds) adaptive streaming and records live videos in several formats like HLS, MP4, etc.

Here are the fundamental features of Ant Media Server:

* Ultra Low Latency Adaptive One to Many WebRTC Live Streaming in Enterprise Edition.
* Adaptive Bitrate for Live Streams (WebRTC, MP4, HLS) in Enterprise Edition.
* SFU in One to Many WebRTC Streams in Enterprise Edition.
* Live Stream Publishing with RTMP and WebRTC.
* WebRTC to RTMP Adapter.
* IP Camera Support.
* Recording Live Streams (MP4 and HLS).
* Restream to Social Media Simultaneously(Facebook and Youtube in Enterprise Edition).
* One-Time Token Control in Enterprise Edition.
* Object Detection in Enterprise Edition.
* H.264,H.265 and VP8 
* WebRTC Data Channels

## Mobile SDKs is Free but Server has Community Edition & Enterprise Edition
Ant Media Server has two versions. One of them is the Community Edition(Free) and the other one is Enterprise Edition. Community Edition is available to [download on Github.](https://github.com/ant-media/Ant-Media-Server)
Enterprise Edition can be purchased [on antmedia.io](https://antmedia.io) 


|      | Community Edition  | Enterprise Edition |
| :---         |     :---:      | :---: |
| Ultra Low Latency <br>One-to-Many WebRTC Streaming    | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| End-to-End Latency     | 8-12 Seconds  | 0.5 Seconds (500ms)  |
| Scaling  | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| RTMP(Ingesting) to WebRTC (Playing)  | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| Hardware Encoding(GPU)  | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| Adaptive Bitrate  | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| Secure Streaming  | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| iOS & Android RTMP SDK  | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| iOS & Android WebRTC SDK  | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| VP8 and H.265 Support  | ![false](images/false-icon.png)  |  ![true](images/true-icon.png)  |
| JavaScript SDK  | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| RTMP, RTSP, MP4 and HLS Support  | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| WebRTC to RTMP Adapter  | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| 360 Degree Live & VoD Streams  | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| Web Management Dashboard  | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| IP Camera Support  | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| Re-stream Remote Streams | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| Open Source | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| Simulcast to all Social Media via RTMP | ![true](images/true-icon.png)  |  ![true](images/true-icon.png)  |
| Support |  Community |  E-mail, On-site  |
| Price |  Free |  Paid  |

## License
The MIT License (MIT).

## Original AntMedia Native WebRTC SDK
[here](https://antmedia.io/free-webrtc-android-ios-sdk/)

## Contact
contact@dreamteam-mobile.com

https://dreamteam-mobile.com/

* We work with platforms: iOS, Android and web.
* We develop event apps, business apps, games, apps for internal distribution, apps for App Store, Google Play.
* We know how to build single apps, app ecosystems and complete integrated solutions (that include API, Admin panel and a mobile app or apps).
* We have knowledge and experience with the following business domains: audio calls and video calls, VOIP apps, navigation and mapping apps, geolocation-based apps, translators, business (B2C) apps, messengers, ticketings systems and many many more.
* We use the tools you want: Swift/Objective-C, Kotlin/Java, Xamarin, ReactNative, Flutter, Ionic