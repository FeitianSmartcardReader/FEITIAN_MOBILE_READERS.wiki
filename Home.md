Welcome to the FEITIAN_MOBILE_READERS wiki!
# About SDK
Feitian mobile reader SDK support all Feitian smart card reader, the reader developed based on different platform, on Windows/Linux/macOS, we using USB and Bluetooth interface. and on mobile platform(Android, iOS) we choose lightning connector and Bluetooth as communication interface.

The mobile SDK support all of those interfaces.

# Implementation of SDK
All Feitian readers are accordance with CCID standard, https://usb.org/sites/default/files/DWG_Smart-Card_CCID_Rev110.pdf, which is industry standard.
on linux and macOS, there have open source driver: https://github.com/LudovicRousseau/CCID. windows system already integrated CCID driver inside windows system, so which means the reader is plug in and play with USB interface, not for Bluetooth interface(need install driver on Windows if you plan using bluetooth as communication interface).

## iOS
Our SDK implement the CCID protocol and envelop API as PC/SC API, user can call PC/SC API directly. and in the low level, it calls ExternalAccessoryFramework for lightning interface, and call CoreBluetooth Framework as Bluetooth interface.

### Key-point
To using the ExternalAcessoryFramework, make sure you have add protocol string in your Info.plist

Specify protocol names that match the target device.
The UISupportedExternalAccessoryProtocols key in your app’s Info.plist must contain one or more protocol names that match protocol names declared by the device.Your app must identify correct protocol names when enumerating connected devices using the External Accessory framework.

## Android
The Android SDK doing the same layer as iOS, in the high level API, we provide PC/SC API and private API, allow user through basic API to operate the reader. and in the middleware, the SDK implement the CCID protocol, and call USB Core framework, Bluetooth framework in android system, and send/receive data from reader.

