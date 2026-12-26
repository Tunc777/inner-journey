INNER JOURNEY – iPhone PWA package

Files:
- index.html: meditation timer and audio experience
- manifest.webmanifest: installable web app metadata
- sw.js: offline cache
- icon-192.png / icon-512.png: app icons

IMPORTANT iPhone installation:
1. Upload the contents of this folder to an HTTPS web host (for example, a private GitHub Pages site or another HTTPS static host).
2. Open the HTTPS address in Safari on iPhone.
3. Tap Share > Add to Home Screen. If offered, enable Open as Web App.
4. Launch from the new Home Screen icon.

This ZIP is a web app package, not a signed native iOS .ipa and cannot be installed directly by tapping the ZIP.
iOS may suspend timers/audio when the screen is locked or the app is backgrounded. The app updates elapsed time when it becomes visible again, but continuous background audio/timer behavior must be tested on the target iPhone. Native-grade background audio requires a native iOS app and appropriate audio background mode.

Audio is synthesized locally in the browser. The Hz option is an audio texture, not a proven brainwave entrainment or treatment. Use comfortable low volume.
