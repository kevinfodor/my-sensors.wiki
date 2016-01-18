This section is a brief explanation regarding the logging feature introduced in version 1.4

In version 1.4 of MySensors, a new logging feature was introduced. It allows the logging of sensor events to the local device storage. Once files are stored they can be retrieved using either the USB storage device interface or by using any file browsing application to send the file via WiFi, Bluetooth, email, etc.

All files are stored in the 'MySensors' folder in the device's primary external storage directory. This will vary from device to device but is typically something like; /storage/emulated/0. For example this may typically be located at '/storage/emulated/0/MySensors'

Upon application launch, if it has not already been saved, a text file named 'MySensors.txt' will be created which details a list of all the sensors found. This file can be viewed with any text editor/viewer. This file is only recorded once. It can be recreated if the menu option 'ReWrite Sensor List' is selected. This may be useful if the text file was already created but you want to force recreating it if sensors have been add/removed for testing purposes.

<div>
<a href="url"><img src="https://github.com/kevinfodor/my-sensors/wiki/images/Sensor%20List%20with%20Menu%20Screen%20Shot.png" align="left" height="320" width="180" ></a>
The main application screen (which lists all the available sensors) also has new menu items will will all you to "Delete All Sensor Logs" and also "Show All Log Files". The latter launches a file browser to where the log files are stored.
<br/>
<br/>
<a href="url"><img src="https://github.com/kevinfodor/my-sensors/wiki/images/Sensor%20View%20Screen%20Shot.png" align="left" height="320" width="180" ></a>
To create a log file for a particular sensor, select the sensor. Note there is a new button at the bottom center of the view called 'Start Logging' press this button to start logging to an automatically generated file.
<br/>
<br/>
Press 'Stop Logging' to stop logging and close the log file.
</div>
<br/>
The logged files (when enabled via the 'Start Logging' button) will have an automatically generated file name in the form:

MySensors_&lt;sensor#&gt;\_&lt;sensor type&gt;\_&lt;yyyymmdd>&gt;\_&lt;hhmmss&gt;.csv

For instance: MySensors_2_Gyroscope_20160110_161905.csv
Would be a Gyroscope log (sensor #2 on this device) collected on January 10th, 2016 at 4:19:05 pm

<div>
</div>
All sensors events will be logged in a csv format easily accessible via a text editor or Excel.

Each time you press 'Start/Stop' logging a new file will be created. If you leave the sensor view, the log will continue, but pressing back from the sensor view will stop logging and close the file.

From the main application view you can access the saved files by selecting the 'Show All Log Files' menu option. Note that to browse the directory where these files are stored you will need to have some sort of file browsing application installed. One of my favorites and very popular application is ES File Explorer File Manager. This application can be found here [ES File Explorer File Manager](https://play.google.com/store/apps/details?id=com.estrongs.android.pop&hl=en)

You may also connect your device to a computer using a USB cable and access the files through the host file system (typically via MTP).
