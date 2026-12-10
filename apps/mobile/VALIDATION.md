# LAUPAY mobile validation record

**Updated:** 10 December 2026. **Source baseline:** `main` at `222dd02` before the Android build changes in this update. Scope is the `apps/mobile/` client and its build configuration. No backend migration, production setting, provider operation or real-money transaction was performed.

## Checks passed

| Check | Result | Notes |
|---|---|---|
| `npm ci` | PASS | Clean install from `package-lock.json`. |
| `npm run typecheck` | PASS | TypeScript `tsc --noEmit`. |
| `npm run lint` | PASS | Expo ESLint. |
| `npx expo install --check` | PASS | Expo SDK 58 package versions are compatible. |
| `npx expo prebuild --platform android --no-install --clean` | PASS | Generated the Android project with the updated Expo config. |
| `actionlint .github/workflows/mobile-apk.yml` | PASS | GitHub Actions workflow syntax check. |
| `git diff --check` | PASS | No whitespace errors. |

The manual **LAUPAY Android APK** workflow is configured to run on a hosted Ubuntu x64 runner. It runs `npm ci`, typecheck, lint and Expo prebuild, then builds and verifies the Android release-variant APK and uploads it as `laupay-android-apk`. This record was written before the first hosted workflow dispatch. The APK is intended for internal testing and uses the Android debug keystore; production signing needs a separately managed release keystore. The EAS `preview` profile also outputs an APK, while `production` outputs an AAB and requires access to the linked Expo account.

## Dependency audit

`npm audit fix` ran without `--force` and updated the vulnerable `cross-spawn` dependency. The audit then reported **3 moderate**, **0 high** and **0 critical** advisories, all involving Expo's `@expo/fingerprint` / `minimatch` dependency tree. The forced fix proposed downgrading Expo to `52.0.49`; this breaking change was not applied, so Expo SDK 58 remains in place.

## Not tested

- No dedicated mobile unit or integration test suite is configured.
- Backend unit/e2e tests were not rerun in this mobile build pass; `SANDBOX-TEST-REPORT.md` is historical evidence, not a fresh result.
- No Android emulator or physical device installation was performed in this sandbox. The hosted workflow is the configured Android build route.
- No live provider, production customer data or real-money transaction was tested.
- No claim is made that provider credentials, payout fulfillment, OS push delivery, biometric step-up or rewards/referrals are enabled. The custom PIN keypad, native share sheet and responsive layout still need physical Android verification.

## Security and integrity notes

Backend responses remain authoritative for wallet balance, ledger entries, final prices, transaction status, withdrawal eligibility and dispute ownership. The mobile client does not fabricate financial data, credit a wallet after a checkout return, bypass PIN/eligibility controls or convert pending/unknown states into success. The server-side order-risk assessment remains an always-allow placeholder, not fraud protection.

The app's default API URL is the live LAUPAY API. For validation, use an authorized staging endpoint and test account. Before a production release, configure production signing securely, test the artifact on supported Android devices, rerun relevant backend suites and review advisories against the supported Expo SDK version.
