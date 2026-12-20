# MLBFD Android app

This is the supported phone client for the [MLBFD demo](../../README.md). It opens the server's web interface in an Android WebView. The phone handles QR scans and location requests. The laptop runs the account, payment and fraud checks.

## Connect to the server

1. Start the server on a network the phone can reach. Follow the [phone setup guide](../../README_PHONE_APP.md) for network and OTP settings. A server listening only on `127.0.0.1` is reachable only on the laptop.
2. Install `mlbfd-app.apk` from [Releases](https://github.com/chiragparamesh/Major-Project/releases/latest). Enter the current laptop IP address, an address with a port, or the full HTTPS address of your own server.
3. Tap **Connect**. The app checks `/api/register/timing_token`, saves the server address and opens `/user/login`. A bare IP uses HTTP on port 5000. A path pasted after the address is discarded.

If the hotspot changes the laptop's IP, press Back and choose **Change server address**. If only the page is stale, choose **Reload page**. Use a test account and virtual funds.

## Check the client

Run these commands from `flutter_app/mlbfd_app` with Flutter 3.47.9.

```bash
flutter pub get
flutter test
```

The [tests](test/widget_test.dart) check how the app accepts, cleans and rejects server addresses. For a device check, reconnect after restarting the app, confirm that the login screen loads and try the camera and location prompts separately. The [entry point](lib/main.dart) contains the connection check, WebView and native bridge.
