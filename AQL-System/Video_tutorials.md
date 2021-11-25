# Videos
The videos below are **demo/tutorial videos** that mainly show how to use the AQL-System to build a cooperative analysis.

For each video everything that is mentioned is denoted/linked under the respective video. 
Given credentials etc. may differ from those visible in the videos.
All filepaths in the videos are relative to the authors system.

## Video 00: Configuring an AQL-System
In this video it is explained how to configure an AQL-System that uses an AQL-WebService as tool provider. With this configuration everything shown in all the videos below can be done.

<center><video src="https://FoelliX.de/videos/tutorials/AQL/video_00.mp4" poster="https://FoelliX.de/videos/tutorials/AQL/splash.png" controls="controls" style="width: 561px"></video></center>

- AQL-System (2.0.0 or newer) [[Download]](https://github.com/FoelliX/AQL-System/releases)
- Configuration Wiki Page [[Link]](https://github.com/FoelliX/AQL-System/wiki/Configuration)
- AQL-WebService [[Github]](https://github.com/FoelliX/AQL-WebService)
	- Online status [[Link]](http://vm-fpauck.cs.upb.de/AQL-WebService)
	- Credentials (free account):
		- URL: `http://vm-fpauck.cs.upb.de/AQL-WebService/config`
		- Username: `free`
		- Password: *blank* (no password required)
	- Credentials (private account):
		- Contact FoelliX [[Mail]](mailto:aql-private-account@FoelliX.de)
- Android platform files [[Download]](https://github.com/Sable/android-platforms)
- Android build tools [[Download]](https://developer.android.com/studio#downloads)
- DroidBench app `DirectLeak1.apk` [[Download]](https://github.com/secure-software-engineering/DroidBench/blob/develop/apk/AndroidSpecific/DirectLeak1.apk)
- Queries & Commands
	1. `java -jar AQL-System-2.0.0.jar`
	2. `Flows IN App('DirectLeak1.apk') ?`
	3. `java -jar AQL-System-2.0.0.jar -c "http://vm-fpauck.cs.upb.de/AQL-WebService/config, free"`
	4. `java -jar AQL-System-2.0.0.jar -q "Flows IN App('DirectLeak1.apk') ?" -view`

## Video 01: Inter-App Taint Analysis
This video explains how to build a first cooperative analysis. In this case an inter-app taint analysis is constructed.

<center><video src="https://FoelliX.de/videos/tutorials/AQL/video_01.mp4" poster="https://FoelliX.de/videos/tutorials/AQL/splash.png" controls="controls" style="width: 561px"></video></center>

- 1st AQL-System example `SIMApp.apk` [[Download]](https://github.com/FoelliX/AQL-System/blob/master/examples/scenarios/simsms/SIMApp.apk)
- 2nd AQL-System example `SMSApp.apk` [[Download]](https://github.com/FoelliX/AQL-System/blob/master/examples/scenarios/simsms/SMSApp.apk)
- Cooperative strategy file `rules.xml` [[Download]](https://FoelliX.de/videos/tutorials/AQL/rules.xml)

## Video 02: Automatic Cooperative Analysis
Find out how to build a bigger cooperative analysis in this video.  
(*Remark 1:* When explaining the query for AppB it should be "native code" not "reflection".)  
(*Remark 2:* Functionalities explained in detail in Video 05 are already used in this video. Feel free to watch video 05 first.)

<center><video src="https://FoelliX.de/videos/tutorials/AQL/video_02.mp4" poster="https://FoelliX.de/videos/tutorials/AQL/splash.png" controls="controls" style="width: 561px"></video></center>

- 1st CoDiDroid example `AppA.apk` [[Download]](https://github.com/FoelliX/CoDiDroid/blob/master/example/AppA.apk)
- 2nd CoDiDroid example `AppB.apk` [[Download]](https://github.com/FoelliX/CoDiDroid/blob/master/example/AppB.apk)
- CoDiDroid strategy file `CoDiDroid.xml` [[Download]](https://FoelliX.de/videos/tutorials/AQL/CoDiDroid.xml)

## Video 03: Reduce False Positives I (Slicing)
The first attempt presented to reduce false positives found by an analysis is based on slicing.
The video shows how to use a slicer in a query.  
(*Remark:* Functionalities explained in detail in Video 05 are already used in this video. Feel free to watch video 05 first.)

<center><video src="https://FoelliX.de/videos/tutorials/AQL/video_03.mp4" poster="https://FoelliX.de/videos/tutorials/AQL/splash.png" controls="controls" style="width: 561px"></video></center>

- Jicer example `debugJicerRunEx_new.apk` [[Download]](https://github.com/FoelliX/Jicer/blob/master/example/debugJicerRunEx_new.apk)

## Video 04: Reduce False Positives II (Double Checking)
For this seconds attempt we will use a second analysis tool to double check our results.  
(*Remark:* When speaking about the empty result of "FlowDroid", "HornDroid" was actually meant.)

<center><video src="https://FoelliX.de/videos/tutorials/AQL/video_04.mp4" poster="https://FoelliX.de/videos/tutorials/AQL/splash.png" controls="controls" style="width: 561px"></video></center>

- DroidBench app `DirectLeak1.apk` [[Download]](https://github.com/secure-software-engineering/DroidBench/blob/develop/apk/AndroidSpecific/DirectLeak1.apk)
- DroidBench app `Merge1.apk` [[Download]](https://github.com/secure-software-engineering/DroidBench/blob/develop/apk/Aliasing/Merge1.apk)
- Operator `CHECK` [[Github]](https://github.com/FoelliX/AQL-CheckOperator)

## Video 05: Dynamic Sources & Sinks
This video explains how to use custom variable, for example, custom sources and sinks computed at the time of analysis.  
(*Remark:* "Next video" refers to Video 02.)

<center><video src="https://FoelliX.de/videos/tutorials/AQL/video_05.mp4" poster="https://FoelliX.de/videos/tutorials/AQL/splash.png" controls="controls" style="width: 561px"></video></center>

- (Custom) Variables Wiki Page [[Link]](https://github.com/FoelliX/AQL-System/wiki/Variables)
- Mock-up Sources and Sinks file `LOCtoSMS.txt` [[Download]](https://FoelliX.de/videos/tutorials/AQL/LOCtoSMS.txt)