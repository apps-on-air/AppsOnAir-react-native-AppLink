## 2.2.0

* Update native iOS dependency `AppsOnAir-AppLink` to 2.1.1
* **Action required (iOS):** new native versions are published to the AppsOnAir CocoaPods specs repo, because CocoaPods Trunk is read-only since 2 December 2026. Add both lines to the top of your `ios/Podfile`, then run `pod install --repo-update`:

  ```ruby
  source 'https://github.com/apps-on-air/cocoapods-specs.git'
  source 'https://cdn.cocoapods.org/'
  ```

## 2.1.0

* Introduced `getAppLinkInfo()` method.
    * Fetches link details on demand using the `shortId` and `urlPrefix`. Only returns data for links belonging to your configured `AppsonairAppId`.
    * When the link was created with AppsFlyer params, the response includes an `appsFlyer` object inside `data`.

* Updated iOS native dependency `AppsOnAir-AppLink` to `2.1.0`.
    * Added iOS 27 support (apps built with the iOS 27 SDK must use the UIScene lifecycle; the SDK detects the scene delegate automatically).
    * The same link received twice within 2 seconds is processed only once.
* **Breaking:** Minimum iOS version is now 15.0.

## 2.0.1
- Native dependency update.

## 2.0.0

* `getReferralInfo()` is now deprecated, use `getAttributionInfo()` instead.

* Introduced `getAttributionInfo()` method.
    * Returns the same data as `getReferralInfo()` with additional `isFirstLaunch`, `firstInstallTime`, `isConsumed` and `attributionStatus` fields included in the response.

* Introduced `onAttributionListener()` listener.
    * When an attribution is detected, and again every time the app returns to the foreground so the payload stays current.

* Added `appsFlyer` and `attributionTtl` params to `AppLinkParams` for AppsFlyer attribution support in `createAppLink` method.

**Deprecated:**

* `onReferralLinkDetected()` — use `onAttributionListener()`.
* `getReferralInfo()` and `getReferralDetails()` — use `getAttributionInfo()`.

## 1.2.5

- Improvements & fixes.

## 1.2.4

- Improvements & fixes.

## 1.2.3

- Referral tracking enhancement.

## 1.2.2

- iOS dependency upgrade

## 1.2.1

- Dependencies upgrade and improvements

## 1.2.0

- `getReferralDetails()` method is now deprecated use `getReferralInfo()` instead.

- Introduced `onReferralLinkDetected()` listner.
  - It is triggered only when the app is installed and launched for the first time with a referral details.

## 1.1.5

- Add Objective-C++ support

## 1.1.4

- Added additional information in Referral Details

## 1.1.3

- @ReactModule crash fix in Android

## 1.1.2

- Update native dependency

## 1.1.1

- Documentation Update

## 1.1.0

- Parameters have been standardized to camelCase across the project.
- SocialMeta params will now be an object.
- Example usage has been updated for clarity and consistency.
- README.md has been improved to reflect the latest changes and usage patterns.

## 1.0.2

- Fix Type issue for CreateAppLinkResponse

## 1.0.1

- Readme file updated.

## 1.0.0

- Initial stable release.

## 0.1.1

- Update native dependency

## 0.1.0

- Update native dependency

## 0.0.1

- Initial Release (Beta)
