As it turns out, there is some inherent difficulty viewing externally written files from Android applications. Much of the issue can be read about on the web. In fact a multi-year issue has been documented here [https://code.google.com/p/android/issues/detail?id=38282] and here [https://code.google.com/p/android/issues/detail?id=195362].

The most reliable way I have found to do this is the following;

* Use the MySensors application to log sensor events. See Wiki [Logging Sensor Events](https://github.com/kevinfodor/my-sensors/wiki/Logging-Sensor-Events)
* Connect your device via USB to a host computer.
* Install a 'rescan media' application which when run, will force a 'rescan' of your media files. Of which the MySensors log files will be rescanned and made available via the USB mounted drive. There are many 'rescan media' applications available in the Play Store. Once I have used can be found here: [Rescan SD Card!](https://play.google.com/store/apps/details?id=com.uberullu.rescansd&hl=en) created by [sTOOPIDfiG](https://play.google.com/store/apps/developer?id=sTOOPIDfiG)
* At your computer use your file explorer to locate the attached device's USB drive and find the 'MySensors' folder where the log files are stored.
* Press F5 or 'Refresh' on the folder.
* Your files should be visible and readable now.

Another fool-proof way is to simply power-cycle your device. But I find this extremely inconvenient.

When a better way becomes available I will try to incorporate it.


