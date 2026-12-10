# LAUPAY mobile validation record

**Updated:** 10 December 2026. **Source baseline:** `main` at `57c3a3e`; this Android SDK fix is being tested on branch `fix/android-platform-36`. No backend migration, production setting or real-money operation was performed in this mobile change.

## Checks passed locally

| Check | Result | Notes |
|---|---|---|
| `npm ci` | PASS | Clean install from `package-lock.json`. |
| `npm run typecheck` | PASS | TypeScript `tsc --noEmit`. |
| `npm run lint` | PASS | Expo ESLint. |
| `npx expo install --check` | PASS | Expo SDK 58 package versions are compatible. |
| `npx expo prebuild --platform android --no-install --clean` | PASS | Generated native Android project. |
| Generated SDK config | PASS | Compile/target SDK 36 and Build Tools `36.0.0` appear in `android/gradle.properties`. |
| `actionlint .github/workflows/mobile-apk.yml` | PASS | GitHub Actions workflow syntax check. |
| `git diff --check` | PASS | No whitespace errors. |

## Hosted APK build

The first hosted workflow run, [48561789790](https://github.com/auwal11/laupay/actions/runs/48561789790), failed during SDK package installation because `platforms;android-37` was not available from the runner's SDK Manager. It failed before Gradle ran. Android's current stable platform docs identify Android 16 as API 36 ([Android SDK platform releases](https://developer.android.com/tools/releases/platforms)). Expo's supported `expo-build-properties` plugin lets prebuild set `compileSdkVersion`, `targetSdkVersion` and `buildToolsVersion` ([Expo BuildProperties](https://docs.expo.dev/versions/latest/sdk/build-properties/)). This fix pins compile/target SDK to 36 and Build Tools to `36.0.0`; the hosted rerun is pending at the time of this record.

The hosted workflow builds a release-variant APK on Ubuntu x64, verifies its signature and package ID, then uploads `laupay-android-apk`. It is intended for internal testing and uses the Android debug keystore. It is not production-signed and must not be submitted to Google Play. Production signing needs a separately managed release keystore. EAS `preview` outputs an APK, while `production` outputs an AAB and requires access to the linked Expo account.

## Dependency audit

`npm audit fix` ran without `--force` and updated the vulnerable `cross-spawn` dependency. The audit reported **3 moderate**, **0 high** and **0 critical** advisories, all involving Expo's `@expo/fingerprint` / `minimatch` dependency tree. The forced fix proposed downgrading Expo to `52.0.49`; this breaking change was not applied, so Expo SDK 58 remains in place.

## Not tested

- No dedicated mobile unit or integration test suite is configured.
- Backend unit/e2e tests were not rerun in this mobile build pass; `SANDBOX-TEST-REPORT.md` is historical evidence, not a fresh result.
- No Android emulator or physical device installation was performed in this sandbox.
- No live provider, production customer data or real-money transaction was tested.
- No claim is made that provider credentials, payout fulfillment, OS push delivery, biometric step-up or rewards/referrals are enabled. The custom PIN keypad, native share sheet and responsive layout still need physical Android verification.

## Security and integrity notes

Backend responses remain authoritative for wallet balance, ledger entries, final prices, transaction status, withdrawal eligibility and dispute ownership. The mobile client does not fabricate financial data, credit a wallet after a checkout return, bypass PIN/eligibility controls or convert pending/unknown states into success. The server-side order-risk assessment remains an always-allow placeholder, not fraud protection.

The app's default API URL is the live LAUPAY API. For validation, use an authorized staging endpoint and test account. Before a production release, configure production signing securely, test the artifact on supported Android devices, rerun relevant backend suites and review advisories against the supported Expo SDK version.
