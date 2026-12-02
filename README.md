[README.md](https://github.com/user-attachments/files/35767149/README.md)

<p align="center"><img src="Resources/AppIcon.png" width="160" alt="Mac ID icon"></p>

<h1 align="center">Mac ID</h1>
<p align="center"><b>Unlock your Mac with your face.</b><br>Face ID–style unlocking for any Mac with a camera. Private, on-device, free.</p>

Mac ID brings a Face ID–style unlock to Macs that don't have Face ID. Wake your Mac or press <kbd>⌃</kbd> + <kbd>⌥</kbd> at the lock screen, look at the camera and blink. Mac ID checks it's really you and unlocks your Mac in a couple of seconds. A Face ID–style animation drops out of the notch while it scans.

Everything happens on your Mac. Your face never leaves it, nothing is sent anywhere, and there are no accounts, ads or tracking.

## How it works

- **At the lock screen**, wake the screen or press <kbd>⌃ Control</kbd> + <kbd>⌥ Option</kbd> and look at the camera.
- Mac ID checks four things before it unlocks:
  - **It's you:** the face matches the one you saved, all through the scan, not just once.
  - **It's alive:** both eyes blink together, like a real blink, so a photo can't pass.
  - **You're paying attention:** your eyes are looking at the camera.
  - **It's only you:** no second person in view, and no photo or phone-screen edges around the face.
- If all four pass, it types your Mac password into the lock screen for you. Live check chips light up as each one passes.
- A Face ID–style animation drops out of the notch while it scans.
- Everything stays on your Mac. Your face is kept only as numbers (never photos), and your password is encrypted with a key held in your Keychain. Nothing is sent anywhere.

## Install

1. Download `MacID.zip` from the latest release and unzip it.
2. Move **Mac ID** to your Applications folder.
3. The app isn't notarised by Apple, so the first time: right-click **Mac ID** → **Open** → **Open**.
4. Follow the three setup steps: scan your face, save your Mac password, allow Camera and Accessibility.

Requires macOS 14 or later, Apple silicon or Intel.

## Good to know

Mac ID uses your regular 2D camera, so it's a convenience, not a replacement for your password. A photo can't fool it because it needs a blink, but a video of you or a good deepfake could. After 5 scans that don't match, face scans lock until you use Touch ID or your password. If your password changes, auto-unlock switches itself off after one try.

## Privacy and legal

Mac ID makes no network connections. Your face is kept only as numbers (never photos) and, with your Mac password, encrypted on your Mac. Nobody else ever receives it, including us.

- [Privacy Policy](Legal/PRIVACY.md)
- [Terms of Use](Legal/TERMS.md): please read the security limits in section 2
- [Licence](Legal/LICENSE.md): free for personal use; not open source
- [Security](Legal/SECURITY.md): how it protects you, and how to report a problem
- [Third-party notices](Legal/THIRD_PARTY_NOTICES.txt)

By downloading or using Mac ID you agree to the Licence and Terms of Use.

## Credits

Face recognition by the SFace model (OpenCV Zoo, Apache 2.0), run with ONNX Runtime (Microsoft, MIT). Face detection by Apple's Vision framework. See [THIRD_PARTY_NOTICES.txt](Legal/THIRD_PARTY_NOTICES.txt).

© 2026 Cliqr. All rights reserved. Contact: cliqrco@gmail.com
