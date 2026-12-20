# MLBFD Sender

This older native Flutter client lets a registered user initiate virtual transfers, scan a QR code and review transaction history. For the supported Android demo, use [MLBFD Android](../mlbfd_app/README.md) and the [phone setup guide](../../README_PHONE_APP.md).

## Connect

1. Start the [MLBFD backend](../../README.md) on a network the phone can reach.
2. On the first screen, enter the full base URL with its scheme and port, for example `http://192.168.1.10:5000`. Replace the example IP with your laptop's current address. Leave off `/user/register` and `/api`.
3. The [server screen](lib/screens/server_url_screen.dart) checks `/api/register/timing_token`. On success it saves the address and opens the login and registration screen. Use separate active test accounts for sending and receiving.

## Check a virtual transfer

Open [Send Money](lib/screens/send_money_screen.dart), enter a registered demo recipient and a small test amount, then review the payee and amount. Use the payment PIN when prompted. If the server requests verification, complete that step before checking both accounts’ histories. A pending transfer should not be counted as completed.

## Development checks

The project metadata records Flutter 3.41.6 with Dart 3.11.4. Use this SDK to reproduce the existing lockfile. Run `flutter pub get`, `flutter analyze` and `flutter test` from `flutter_app/sender_app`. The [existing widget test](test/widget_test.dart) still expects the Flutter starter counter and a plus button. The [app](lib/main.dart) starts with server setup or registration, so that test does not verify the transfer flow.

See the [native APK notes](../../README_APK.md) for the older build setup.
