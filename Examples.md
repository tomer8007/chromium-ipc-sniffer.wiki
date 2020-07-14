Here are some examples of traffic you can see while performing different operations in the browser. 

## Creating new tab
Mojo's Invitations mechanism in action, setting up the mojo channel in the new process.

![](https://github.com/tomer8007/chromium-ipc-sniffer/blob/master/screenshots/creating_new_tab.png)
## Playing DRM-protected media (e.g Spotify, Netflix, ...)
The renderer sends encrypted audio to the Content Decryption Module (CDM) process, gets back decrypted audio, and then sends it to the Audio Process for playback.

![](https://github.com/tomer8007/chromium-ipc-sniffer/blob/master/screenshots/cdm_decryption.png)
## Legacy IPC
![](https://github.com/tomer8007/chromium-ipc-sniffer/blob/master/screenshots/legacy_ipc.png)
