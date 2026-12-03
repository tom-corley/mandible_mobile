# mandible_mobile

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Running on an iPhone over Wi-Fi

iOS is signed with the personal team `6U59PU4L43` and bundle ID `com.tomcorley.mandibleMobile`.

One-off setup:

1. Plug the phone in once, open `ios/Runner.xcworkspace` in Xcode, then in Window > Devices and Simulators tick "Connect via network". After that the cable is not needed.
2. Turn on Developer Mode on the phone (Settings > Privacy & Security).
3. After the first install, trust the developer on the phone (Settings > General > VPN & Device Management).
4. On first launch, tap Allow on the local network prompt. The debugger finds the app through it.

Then, with the phone unlocked and on the same network as the Mac:

```sh
flutter devices          # phone shows as "(wireless)"
flutter run -d iPhoneTC  # hot reload works as normal
```

A free personal team's profiles last 7 days. If the app stops opening, run it again and the profile renews.

## Android

The Android SDK is not installed on this Mac yet. Once it is, pair a phone with `adb pair <ip>:<port>` (Developer options > Wireless debugging), then `flutter run`.
