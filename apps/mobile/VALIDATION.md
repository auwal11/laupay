# LAUPAY mobile validation record

**Updated:** 10 December 2026. **Source baseline:** `main` at `57c3a3e`; the Android API 37 runner fix is being validated on branch `fix/android-platform-36`. No backend migration, production setting or real-money operation was performed in this mobile change.

## Checks passed locally

| Check | Result | Notes |
|---|---|---|
| `npm ci` | PASS | Clean install from `package-lock.json`. |
| `npm run typecheck` | PASS | TypeScript `tsc --noEmit`. |
| `npm run lint` | PASS | Expo ESLint. |
| `npx expo install --check` | PASS | Expo SDK 58 package versions are compatible. |
| `npx expo prebuild --platform android --no-install --clean` | PASS | Generated native Android project. |
| Expo Gradle defaults | PASS | SDK 58 defaults to compile SDK 37, target SDK 36, Build Tools `37.0.0`. |
| `actionlint .github/workflows/mobile-apk.yml` | PASS | GitHub Actions workflow syntax check. |
| `git diff --check` | PASS | No whitespace errors. |

## Hosted APK build

The first hosted workflow run, [48561789790](https://github.com/auwal11/laupay/actions/runs/48561789790), failed while installing `platforms;android-37`; the Ubuntu runner's package is named `platforms;android-37.0`. A second run, [48563066569](https://github.com/auwal11/laupay/actions/runs/48563066569), proved that Expo SDK 58 modules require compile SDK 37, so the temporary API 36 override failed AAR metadata validation.

Android's [Android 17 SDK setup](https://developer.android.com/about/versions/17/setup-sdk) specifies compile SDK 37 and lists Android 17 as a preview SDK. The Ubuntu runner-images team documented the `android-37.0` package path and the Gradle compatibility alias in [issue 13859](https://github.com/actions/runner-images/issues/13859). The workflow now installs `platforms;android-37.0` and Build Tools `37.0.0` through SDK Manager preview channel 3, then links `platforms/android-37` to the installed `android-37.0` directory. The app keeps target SDK 36. A new hosted build is pending at the time of this record.

When successful, the workflow builds a release-variant APK on Ubuntu x64, verifies its signature and package ID, then uploads `laupay-android-apk`. It is intended for internal testing and uses the Android debug keystore. It is not production-signed and must not be submitted to Google Play. Production signing needs a separately managed release keystore. EAS `preview` outputs an APK, while `production` outputs an AAB and requires access to the linked Expo account.

## Dependency audit

`npm audit fix` ran without `--force` and updated the vulnerable `cross-spawn` dependency. The audit reported **3 moderate**, **0 high** and **0 critical** advisories, all involving Expo's `@expo/fingerprint` / `minimatch` dependency tree. The forced fix proposed downgrading Expo to `52.0.49`; this breaking change was not applied, so Expo SDK 58 remains in place.

## Not tested

- No dedicated mobile unit or integration test suite is configured.
- Backend unit/e2e tests were not rerun in this mobile build pass; `SANDBOX-TEST-REPORT.md` is historical evidence, not a fresh result.
- No Android emulator or physical device installation was performed in this sandbox.
- No APK has yet passed the hosted build and verification workflow.
- No live provider, production customer data or real-money transaction was tested.
- No claim is made that provider credentials, payout fulfillment, OS push delivery, biometric step-up or rewards/referrals are enabled. The custom PIN keypad, native share sheet and responsive layout still need physical Android verification.

## Security and integrity notes

Backend responses remain authoritative for wallet balance, ledger entries, final prices, transaction status, withdrawal eligibility and dispute ownership. The mobile client does not fabricate financial data, credit a wallet after a checkout return, bypass PIN/eligibility controls or convert pending/unknown states into success. The server-side order-risk assessment remains an always-allow placeholder, not fraud protection.

The app's default API URL is the live LAUPAY API. For validation, use an authorized staging endpoint and test account. Before a production release, configure production signing securely, test the artifact on supported Android devices, rerun relevant backend suites and review advisories against the supported Expo SDK version.
