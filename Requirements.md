BIMviews uses the latest technologies, that are not always available on any system.

# Minimum requirements

You need a browser with Web Socket support. Also if you are connecting through a proxy server (chances are high if you work at a large corporation), that proxy server needs to support Web Sockets.

# 3D

For viewing in 3D you need:
- A videocard + drivers supporting OpenGL
- A browser with WebGL support that is also enabled (a recent version of Google Chrome, Firefox, Opera or Safari)

Internet Explorer might work, but we do not support it, and we never will.

Safari on windows is not supported (by Apple anymore). Safari on OSX requires you to explicitly enable WebGL http://onvert.com/guides/enable-webgl-safari/.

# Testing

Please let us know if you have a os/browser/version combination that is not in the list

| Date | OS | Browser | Version | Basic Functionality | 3D | Extra |
| ------------- |------------| -----|-----|-----|-----|-----|
| 24-06-2014 | Windows 7 - 64 | Google Chrome | 1.3.2 | Yes | Yes | |
| 24-06-2014 | Windows 7 - 64 | Opera | 1.3.2 | Yes | Yes | |
| 24-06-2014 | Windows 7 - 64 | Safari 5 | 1.3.2 | No | No | WebSocket implementation is faulty in this version of Safari, no possibility to show a useful error message |
| 24-06-2014 | OSX 10.9.3 - 64 | Safari 7 | 1.3.2. | Yes | Yes | |