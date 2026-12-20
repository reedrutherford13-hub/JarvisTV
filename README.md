# JarvisTV 🔵

A Jarvis-powered home screen for your Fire TV Stick, plus a phone remote ("Jarvis Link").

## Build (from your Chromebook)
1. New **public** GitHub repo → upload everything in this folder (keep the `.github` folder!).
2. Actions tab → "Build JarvisTV" runs automatically (~5 min).
3. The APK gets posted to Releases as `JarvisTV.apk`.

## Install on the Fire TV
1. Fire TV: Settings → My Fire TV → Developer options → turn on **Apps from Unknown Sources** for **Downloader**.
   (No developer options? Settings → My Fire TV → About → click the device name 7 times.)
2. Install the **Downloader** app from the Fire TV store.
3. In Downloader, type: `github.com/YOUR-NAME/YOUR-REPO/releases/download/latest/JarvisTV.apk`
4. Install → Open. Jarvis greets you.

## Connect your phone
- The TV shows `JARVIS LINK http://192.168.x.x:8080` top-left. Open it in Chrome on your phone (same Wi-Fi).
- Chrome ⋮ → **Add to Home screen** = Jarvis button on your phone.
- Pick a brain under BRAIN, paste your key, save.

## Talking
- Phone: type, or use your keyboard's mic.
- TV: press the ☰ (menu) button on the remote.
