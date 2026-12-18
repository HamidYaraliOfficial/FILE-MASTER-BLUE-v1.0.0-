# English guide — File Master Blue (فایل مستر) v1.0.0

Developers: Hamid & Hamed Yarali (حمید و حامد یارعلی)

## 1) Install on a phone
1. Copy `APK/file-master-blue-1.0.0-release.apk` to the phone.
2. Tap it. If Android says installs from this source are blocked, allow the source in that dialog and install again.
3. Open the app, finish the 3-step intro; Android's folder picker opens: choose a folder (for example Documents or Pictures) and tap "Use this folder".
4. The app declares **no permissions**; it can reach only folders you grant. Add more folders from Files → Add a folder or Settings.

**Important:** this version was **not tested on a real phone or emulator** (only the UI in Chromium with a bridge test double, and the pure-Java core on a JVM). Please try it on your phone first. If something fails, send a screenshot: Settings → Report a problem prepares technical details without file names, and if the app hangs on the loading screen it prints the stage, error, WebView version and screen size after about 12 seconds.

## 2) Real-device test checklist
- [ ] App starts, does not hang on loading; Persian is right-to-left (Settings → Language).
- [ ] Add a folder, browse, preview image/PDF/text, play video and audio.
- [ ] Copy and move a small file and a folder; rename; delete (must ask for confirmation).
- [ ] Scan storage; large files; duplicates (make two copies of one file).
- [ ] Create a ZIP and extract it; a password-protected ZIP must show "not supported".
- [ ] Vault: create, add a file, send the app to background and come back (must be locked), view, export.
- [ ] Android Back: goes back one step and exits only on the Home screen.

## 3) Uploading to Cafe Bazaar / Myket
1. Create a new app in the Bazaar developer panel; category: **tools / utilities** (this is not a game).
2. Upload `APK/file-master-blue-1.0.0-release.apk`. Bazaar rejects APKs signed with the debug certificate (`CN=Android Debug`); this APK uses a dedicated release key.
3. Copy the texts from `Store/STORE_TEXTS.txt`: Persian and English names (name only), short and full descriptions, reviewer note.
4. Icon: `Store/icon-512x512.png`. Images: `Screenshots/fa` and `Screenshots/en` (1600×900). They are simulations rendered from the app, not photos of a real phone.
5. Choose the age rating yourself. Publishing takes up to 3 working days (Thursday and Friday are not working days); messages go to the developer's registration e-mail.
6. Myket: same APK, texts and images. Check field limits and image sizes in the Myket panel; I am not sure of its current limits.

## 4) The signing key — the most important thing
- `Keystore/` holds `file-master-blue-release.jks`; the password is in `KEYSTORE_INFO.txt`.
- **Every future update must be signed with this same key.** If it is lost you can never update the app. Keep at least two offline backups.
- The key is for this app only. Never put it on GitHub, in chat or in e-mail.
- Honest note: this key was generated in a cloud environment. If you want a key that only ever existed on your own computer, create a new one **before the first release** with `npm run keystore` (in `Source/`) and rebuild with `npm run build:apk`; then discard this one. A key cannot be changed after publishing.

## 5) Rebuild
```bash
cd Source
sudo apt-get install openjdk-21-jdk-headless aapt dalvik-exchange zipalign apksigner   # or Android build-tools
npm ci
npm run build:apk     # output: Source/build/out (reads the key from ../Keystore)
```
- To release an update: raise `version` in `package.json` (1.0.1 → versionCode 10001).
- On Windows use Android Studio (`android/`) or run the scripts in WSL. The Gradle and GitHub Actions paths are written but were not executed.
- A clean rebuild (`npm ci`) from this Source produced an APK with identical payload (dex, resources, web assets) to the delivered one; only the signature differs.

## 6) Limits (honest)
- Only granted folders; Android 11+ blocks choosing the whole storage, Download itself and Android/data.
- ZIP only (no password-protected ZIP, RAR, 7Z, TAR).
- No Wi-Fi transfer, cloud accounts, backup manager or biometric lock.
- Similar-photo detection is an estimate; video seeking depends on the storage provider.
- Differences from your template: javac+aapt+dx instead of apktool (no decoded WebView shell template was available) and apksigner instead of uber-apk-signer (it omits v1 signatures for minSdk 24, so v1 was forced on). Orientation is free (not landscape-only); immersive full-screen and keep-screen-on were not used because this is not a game.
