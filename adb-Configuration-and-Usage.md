This page provides useful information on how to setup and configure the Android **adb** platform tool. It offers instructions on how to enable and use USB debugging.

# Configure Android Device

1. On the Android device (i.e. phone, tablet, etc.), enable the "Developer" options. Instructions for doing this can be found on the [Configure on-device developer options](https://developer.android.com/studio/debug/dev-options) web page.
2. On the Android device, turn no "USB debugging". Instructions for doing this can also be found on the [Configure on-device developer options](https://developer.android.com/studio/debug/dev-options) web page.

# Configure Host Development Platform

1. The Ubuntu 18.04 LTS 64-bit host development platform needs to be configured for USB debugging. Instructions for configuring the Linux platform can be found on the [Set up a device for development](https://developer.android.com/studio/run/device#setting-up) web page.

# Troubleshooting

## ADB Android Device Unauthorized

If the command "_adb devices_" shows the device as unauthorized, then try the following:

1. Check if the device is authorized.
<br>
~~~~
<ANDROID_SDK_HOME>\platform-tools>adb devices
List of devices attached
4df798d76f98cf6d        unauthorized
~~~~

2. Revoke USB Debugging on device.
<br>
If the device is shown as unauthorized, go to the developer options on the device and click "Revoke USB debugging authorization".

3. Restart ADB Server
<br>
Restart the adb server by using:

~~~~
adb kill-server
adb start-server
~~~~

4. Reconnect the device
<br>
The device will ask if you agree to connect the computer id. You need to confirm it.

5. Now Check the device
<br>
~~~~
adb devices
<ANDROID_SDK_HOME>\platform-tools>adb devices
List of devices attached
4df798d76f98cf6d        device
~~~~~
<br>
It is now authorized!
