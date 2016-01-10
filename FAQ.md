**Q: In version 1.3, what is this "logging" feature about?**

A: I should explain as this feature is somewhat misleading. I added the ability to enable/disabling logging in a previous version. This logging refers to application debug logging for the app to the Android LogCat. This debug logging (real-time) can be viewed using the ADB interface (USB) to the Android Tool Kit running in Eclipse. If you have these tools, you will see when the device is plugged in, and "logging" is enabled for a sensor you will see some formatted debug output for sensor events. The reason this was provided as an enable/disable option was that some users have informed me that it had the effect of slowing down the event responses. So I added the capability to turn it off. Refer to Issue #8 against the project.

Unfortunately, this should not be mistaken for "logging to a file" which is probably what most people would have expected this does. However since the v1.3 release I have had some requests for simple text file logging. So I have addressed this as part of my response to Issue #9.

**Q: So, in version 1.4, what is this "logging" feature about?**

A: I have added a new logging feature which will write each sensor's event data to a Comma Separated Variable (CSV) file on your device. The logged files (when enabled via the 'Start Logging' button) will have an automatically generated file name in the form:

MySensors_&lt;sensor#&gt;\_&lt;sensor type&gt;\_&lt;yyyymmdd>&gt;\_&lt;hhmmss&gt;.csv

For instance: MySensors_2_Gyroscope_20160110_161905.csv
Would be a Gyroscope log (sensor #2 on this device) collected on January 10th, 2016 at 4:19:05 pm

Unfortunately to support this feature I did need to add the request for permissions to write to the USB drive supported by your device. I was hesitant on doing this since I think a lot of the appeal for this app was that it had NO special permissions. However I think this is a reasonable trade off. We will see.
