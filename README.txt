INNER JOURNEY – iPhone PWA update (background-audio test build)

Contents:
- index.html: 12-minute meditation timer and media player
- audio/: 12-minute audio tracks for rain, ocean, and forest textures, each with/without phase gongs
- manifest.webmanifest, sw.js, app icons

Update your existing GitHub Pages repository:
1. Extract this ZIP on your iPhone or computer.
2. In the existing GitHub repository, upload/replace index.html and sw.js.
3. Upload the complete audio folder (all six MP3 files). Keep the folder name exactly "audio".
4. Commit the changes. Wait for GitHub Pages to deploy.
5. On iPhone, close the installed app fully, then open the Home Screen app again. If the old version remains, open the Pages URL in Safari and refresh; service worker cache is versioned as v2.

Background audio:
The app now plays a 12-minute MP3 through an HTML media element. The four phase gongs are embedded at 2:00, 5:00, 8:00, and 10:00 so they can continue with the media stream when the screen is locked. The audio and timer use elapsed wall-clock time to resynchronize when the app returns to the foreground. Media Session play/pause controls are requested where supported.

Important iOS limitation:
This improves the chance of uninterrupted playback on iPhone, but iOS Safari/Home Screen web apps do not guarantee background playback in every state or iOS version. Test on the target iPhone with the screen locked. If iOS still suspends playback, reliable native-grade background audio requires a native iOS app with the appropriate background audio capability.

Audio tracks are synthetic sound textures, not field recordings. Use comfortable volume. The frequency-tone track is not included in this background-audio test build; it can be added in a later audio-library update.
