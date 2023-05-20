Here are some examples of traffic you can see while performing different operations in the browser. 

## Browsing to https://mybatterystatus.com
The renderer calls the browser's [QueryNextStatus](https://source.chromium.org/chromium/chromium/src/+/faf34a95a93ff46eb36000dab45cf66e58048b0f:services/device/public/mojom/battery_monitor.mojom;l=14) to get the current battery charging level and gets back the response.

The process is also further shown in [Google's video](https://www.youtube.com/watch?v=o-nR7enXzII).

![](https://github.com/tomer8007/chromium-ipc-sniffer/blob/master/screenshots/querying_battery_status.png)

## Creating new tab
Mojo's [Invitations mechanism](https://chromium.googlesource.com/chromium/src/+/master/mojo/public/cpp/system/README.md#Invitations) in action, setting up the mojo channel in the new process.

![](https://github.com/tomer8007/chromium-ipc-sniffer/blob/master/screenshots/creating_new_tab.png)

## Playing DRM-protected media (e.g Spotify, Netflix, ...)
The renderer sends encrypted audio to the Content Decryption Module (CDM) process, gets back decrypted audio, and then sends it to the Audio Service for playback.

The audio itself is passed over a mojo data pipe (shared memory).

![](https://github.com/tomer8007/chromium-ipc-sniffer/blob/master/screenshots/cdm_decryption.png)
## Legacy IPC
Some components in Chrome still use the old IPC, such as Extensions and GPU process.

![](https://github.com/tomer8007/chromium-ipc-sniffer/blob/master/screenshots/legacy_ipc.png)

## IPCZ
Starting from major 112, Chrome uses the [ipcz](https://chromium.googlesource.com/chromium/src/third_party/ipcz/) library by default instead of Mojo Core. 

This protocol contains a bunch of new messages, and most of the method calls will actually be in shared memory.

![ipcz_screenshot_2](https://github.com/tomer8007/chromium-ipc-sniffer/assets/11458759/704073c9-71f8-4b14-8614-cf31cd18c067)

