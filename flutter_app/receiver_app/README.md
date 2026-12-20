# MLBFD Receiver

This older native Flutter client displays a payment QR code, a demo balance and transaction history. For the supported Android demo, use [MLBFD Android](../mlbfd_app/README.md) and the [phone setup guide](../../README_PHONE_APP.md).

## Connect

1. Start the [MLBFD backend](../../README.md) on a network the phone can reach.
2. On the first screen, enter the full base URL with its scheme and port, for example `http://192.168.1.10:5000`. Replace the example IP with your laptop's current address. Leave off `/user/register` and `/api`.
3. The [server screen](lib/screens/server_url_screen.dart) checks `/api/register/timing_token`. On success it saves the address and opens the login and registration screen. Use separate active test accounts for sending and receiving.

## Check a payment request

Open [Receive Payment QR](lib/screens/receive_screen.dart). Enter a test amount and an optional note. The QR should update as you type. Use only the demo Sender to check it. Confirm the resulting transaction in both accounts’ histories. The [home screen](lib/screens/home_screen.dart) can show a fallback balance if the server request fails, so a displayed balance alone cannot confirm receipt.

## Development checks

The project metadata records Flutter 3.41.6 with Dart 3.11.4. Use this SDK to reproduce the existing lockfile. Run `flutter pub get`, `flutter analyze` and `flutter test` from `flutter_app/receiver_app`. The [existing widget test](test/widget_test.dart) still expects the Flutter starter counter and a plus button. The [app](lib/main.dart) starts with server setup or registration, so that test does not verify the QR and balance flow.

See the [native APK notes](../../README_APK.md) for the older build setup.
