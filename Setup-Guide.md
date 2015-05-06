In this guide: 
* [Prerequisites](https://github.com/moonlight-stream/moonlight-android/wiki/Setup-Guide#prerequisites)
* [Quick Setup Instructions](https://github.com/moonlight-stream/moonlight-android/wiki/Setup-Guide#quick-setup-instructions)
* [Streaming over the Internet](https://github.com/moonlight-stream/moonlight-android/wiki/Setup-Guide#streaming over-the-internet)

***

##Prerequisites
**PC Requirements** 

* NVIDIA GeForce GTX 600/700/800/900 series or GTX 600M/700M/800M series GPU (GT-series GPUs won't work)
* NVIDIA GeForce Experience (GFE) 2.1.1 or higher

**Controller**

Most controllers will work just fine, but the following have been tested:
* Xbox 360 wired/wireless
* PS3 wired (with Sixaxis Enabler app) or wireless (with SixAxis Controller app)
* PS4 wired via USB
* MOGA controller (see note below)
* Amazon Fire Game Controller
* Shield integrated controller

_MOGA controller users_:
If your controller has a switch with A and B, it must be switched to B to be used for streaming. If you have no switch, use the MOGA Universal Driver app.

_SixAxis controller users_:
Use SixAxis in "Native Gamepad" mode. The default button mapping needs to be adjusted to match the standard controller layout for streaming.

**External Mouse and Keyboard**

Using an external mouse as a relative input on Android requires a rooted device. If you want to use an external mouse on your rooted device, you should download "Moonlight for Rooted Devices" on the Play Store or app-root-release.apk from releases.

##Quick Setup Instructions
1. Make sure GeForce Experience is installed, updated, and that you've scanned for games.
2. In most cases, your PC will show up automatically in the PC list. Click the entry in the PC list to start pairing.
3. On your PC, enter the PIN displayed on the Android device and accept the pairing dialog.
4. Choose your PC in the PC list and the app list will be displayed where you can select a game to stream.

##Streaming over the Internet
NVIDIA has disabled UPnP support in GFE 2.4.1, so it is necessary to forward ports manually if you're behind a router. Forwarding ports is only required to stream from outside your network. The following ports must be forwarded for streaming to work:
* TCP 35043, 47984, 47989, 47995, 47996, 48010
* UDP 47998, 47999, 48000

***

This page is under construction