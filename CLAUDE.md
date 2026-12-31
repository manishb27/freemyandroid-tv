# Free My Android TV: notes for Claude

Free My Android as an ordinary app on an Android TV: package `com.freemyandroid.tv` (confirmed by the owner; keep
it), label "Free My Android". It is not a home screen and must never take Home. The phone tool is a separate repo
(`manishb27/freemyandroid`); this repo holds only the TV app.

- `web/` is the whole UI, also runnable in a desktop browser (`tools/serve.py`), where stand-in apps replace the
  bridge (`window.FMA`, `android/src/.../MainActivity.java`). `mini.js` and the looks are plain ES5-compatible JS;
  keep them that way, older TVs run old WebViews.
- No INTERNET permission, ever. Nothing leaves the TV. This TV only reads package states; switching apps off
  stays with the phone tool on a computer, where every change is journalled with its undo.
- `android/fma-tv.keystore` is not in git and must not be lost: every update needs the same key. The app on the
  owner's OnePlus TV is signed with it.
- `web/tvlist.js` comes from the phone tool's `data/packages/androidtv.json` (`tools/tvlist.py`): regenerate it when
  that list changes.
- State (2026-11-27): 0.2 tested on the owner's Xiaomi Mi TV (MiTV-AXSO0, Android 9, 1280 x 720, WebView 81): it fits
  the screen, the remote moves through all three looks, the small apps open and close with Back, All apps lists and
  opens the TV's apps, This TV reads real states (19 of 38 present, 9 off), and Back on the home leaves the app.
  Two fixes came from that set: the wide viewport (the page measured 1920 wide) and flexbox gap (Chromium 81 has none:
  use margins). The OnePlus Y Series has 0.1 installed and has not been checked on screen. Screenshots in `docs/screens/`
  were taken in a browser with sample app names and say so.
- 0.3 (2026-12-31), from the same Mi TV, now on WebView 138: Board's app row is six 16:9 tiles (270 x 152), because
  a TV app's banner is 320 x 180 and the old 201 x 160 tiles cropped the names off; and the Settings sheet's small
  print had the class `quiet`, which is also the Quiet look's class, so it took that look's background. Do not give
  an element a class named after a look (`quiet`, `board`, `list`).
- To check every screen on a real TV: `adb shell am start -n com.freemyandroid.tv/.MainActivity --es show
  board-night/timer` (look, optional `-day`/`-night`, optional `/apps`, `/tv`, `/settings` or a small app's id).
  The same works in a browser as `index.html#board-night/timer`. All 29 screens were shot this way on the Mi TV.
- Keep the README honest: "being built" until it has been checked on a television.

## Installing it for someone

The person may not be technical. Say what you are about to do on their TV before you do it, and let them press the
buttons on the TV.

1. Check `adb` is on the computer (`adb version`). If not, help them install Android's platform-tools.
2. On the TV: Settings → Device Preferences → About → press Build seven times; then Developer options → turn on USB
   debugging and, where the set has it, network debugging (wording differs by brand). Find the TV's IP address under
   Network.
3. `adb connect <ip>:5555`. The TV shows "Allow USB debugging?": they choose Allow (and "Always allow").
4. Download `FreeMyAndroid-TV.apk` from the latest release (`gh release download -R manishb27/freemyandroid-tv`
   or the Releases page) and check its SHA-256 against the release notes.
5. `adb install -r FreeMyAndroid-TV.apk`. It appears in the apps row as Free My Android; open it with
   `adb shell am start -n com.freemyandroid.tv/.MainActivity`.
6. Never change anything else on the TV from here. Cleaning the TV up is the phone tool's job
   (github.com/manishb27/freemyandroid), with its plan and its undo journal.
