# posted_sdk

`posted_sdk` reports app installs to Posted. Posted attributes each install to your ad campaign and reports the conversion to the ad network.

The SDK has two functions. Call them on every app launch; each one sends its report once per install.

- `Posted.reportInstall()` reports the install.
- `Posted.setPurchasesUserId()` is optional. It links the install to a RevenueCat or Superwall user, so purchases can be credited to your campaigns. The purchases themselves come from a webhook (see [Purchases](#purchases)).

The SDK does not report signups or other in-app events.

- [Requirements](#requirements)
- [Get your app ID and API key](#get-your-app-id-and-api-key)
- [1. Install](#1-install)
- [2. Report the install](#2-report-the-install)
- [3. Verify the integration](#3-verify-the-integration)
- [Purchases](#purchases)
- [Configuration](#configuration)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Requirements

- Flutter 3.24+ / Dart 3.5+
- iOS 13.0+, Android 7.0+ (API 24)
- The plugin wraps the native Posted SDKs: `PostedSDK` 1.1.1 on iOS (CocoaPods) and `com.postedapp:posted-sdk` 4.1.1 on Android (Maven Central). Both are pulled in automatically. On web and desktop the SDK does nothing.

## Get your app ID and API key

Both come from your campaign in the [Posted dashboard](https://app.postedapp.com).

1. Open the campaign that promotes your app and click **Set up conversion tracking**. The campaign has to be active or paused, and link to the App Store or Google Play.
2. Click **Start tracking**, then **Copy instructions**. The copied text contains your **app ID** (`app_…`) and an **API key**. If your iOS and Android apps have different app IDs, the instructions list both; use the right one in each build.

Pass these as `appID` and `apiKey` in `PostedConfig`. One API key works for all apps in your account.

To see your keys again, or to create or delete one, open [Settings](https://app.postedapp.com/dashboard/settings) and choose **Conversion tracking API keys**. Only the brand admin can create and delete keys. Deleting a key stops every app that uses it, so release your app with a new key before you delete the old one.

## 1. Install

```sh
flutter pub add posted_sdk
```

Then rebuild the native app (`flutter run`). On iOS, `pod install` runs as part of the build.

## 2. Report the install

Call `Posted.reportInstall()` once per launch, as early as possible: in `main()` before `runApp`, or in your root widget's `initState`.

```dart
import 'package:posted_sdk/posted_sdk.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  Posted.reportInstall(
    const PostedConfig(
      apiKey: '<YOUR_API_KEY>',
      appID: '<YOUR_APP_ID>',
    ),
  );
  runApp(const MyApp());
}
```

You don't need to `await` it. It never throws, and it doesn't block app startup.

## 3. Verify the integration

1. Use a **real device** and a build installed from the App Store, TestFlight or Google Play (internal testing is fine). Simulators and emulators are not a reliable test.
2. Run the app with a **fresh install**. Uninstalling clears the SDK's storage, so a reinstall reports again.
3. Watch the native logs. On Android, filter Logcat by the `PostedApiClient` tag; on iOS, filter Console by the `com.postedapp.posted` subsystem. For iOS, turn on **Action > Include Debug Messages** in Console first, or the success line stays hidden. On success you'll see `Install reported`. On failure, a line starting with `[Posted:INSTALL_ERROR]` (see [Troubleshooting](#troubleshooting)).

`Install reported` means Posted received the install. It doesn't mean the install was matched to an ad.

**Before release:** a TestFlight or debug build proves that your app ID and API key work, but it doesn't switch the campaign to counting installs. That happens after the first install from the App Store or Google Play. Google Play test tracks count too: an internal testing install can switch the campaign before your public release.

**To test attribution**, once the campaign counts installs: open the campaign's own link on the test device, install the app from there, and open it within a few minutes on the same network. Installs from people who didn't use a campaign link are reported but not attributed.

## Purchases

If your app sells through RevenueCat or Superwall, Posted can credit purchases to your campaigns. This needs `posted_sdk` 1.1.1 or newer, and two steps. Without both, no purchases are counted.

### 1. Pass the user ID

Pass the RevenueCat or Superwall user ID to Posted after the purchases SDK is configured.

```dart
await Purchases.configure(PurchasesConfiguration('<REVENUECAT_API_KEY>'));

Posted.setPurchasesUserId(config, await Purchases.appUserID);
```

With Superwall, pass `await Superwall.shared.getUserId()` instead.

Call it on every launch, with the same config as `Posted.reportInstall()`. The ID is sent once per install, and it never throws.

### 2. Add the webhook

Add a Posted webhook in the RevenueCat or Superwall dashboard. Keep any webhook you already have. The exact URL and header are in the setup instructions you copy from a campaign that counts **Purchases**. If the dashboard doesn't offer Purchases, ask your Posted contact to turn it on.

Posted counts a person's first purchase, or their free trial if the campaign counts trials. Sandbox purchases, and purchases from installs that weren't matched to a campaign click, are not counted.

## Configuration

```dart
Posted.reportInstall(PostedConfig config) → Future<void>
```

| Field    | Type     | Required | Description                                      |
| -------- | -------- | -------- | ------------------------------------------------ |
| `apiKey` | `String` | Yes      | API key from your campaign's setup instructions. |
| `appID`  | `String` | Yes      | App ID from your campaign's setup instructions.  |

The native SDKs store three keys, all prefixed with `Posted_`: the "install reported" flag, the "Purchases user reported" flag and a device ID. If the app is uninstalled and reinstalled, the install is reported again.

## Privacy

The SDK does not use the IDFA or the Android advertising ID, does not read the clipboard, and requires no App Tracking Transparency prompt. The plugin and the native iOS SDK ship a privacy manifest (`PrivacyInfo.xcprivacy`).

## Troubleshooting

| Log line                                                        | Meaning                                                                                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `Install reported`                                              | Success. Nothing more is sent for this install.                                                                                            |
| `[Posted:INSTALL_ERROR] Failed to report install: 401`          | Wrong `apiKey` or `appID`. Compare both with your campaign's setup instructions.                                                           |
| `[Posted:INSTALL_ERROR] Failed to report install: 4xx/5xx`      | The backend rejected the report. The SDK retries on the next launch.                                                                       |
| `[Posted:INSTALL_ERROR] Error reporting install`                | No network, or the native plugin was called with blank credentials. The SDK retries on the next launch.                                    |
| `posted_sdk: current platform is not supported`                 | Running on web or desktop. The call is a no-op there.                                                                                      |
| `[Posted:PURCHASES_ERROR] Failed to report purchases user: 404` | Posted has no record of this install. Test with a fresh install.                                                                           |
| `[Posted:PURCHASES_ERROR] …` (anything else)                    | The purchases user was not sent. Check the API key and app ID. The SDK retries on the next launch.                                         |
| Nothing logged                                                  | The install was already reported on an earlier launch, or (iOS) Console is hiding debug messages. Uninstall and reinstall to report again. |

## Example app

See [example](example/README.md) for a minimal app that calls `Posted.reportInstall()` on launch.

## Support

Found a bug or have a question? [Open an issue](https://github.com/thepostedapp/posted-sdk-flutter/issues).
