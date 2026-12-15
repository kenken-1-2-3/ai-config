# NX Android source findings

Inspected 2026-10-12 at repository revision `45fa9881befde39a1880b98bcd6e1c721b37b627`. This is a source/config survey, not a successful native build. Resolve the repository through ai-config `projects.json`; paths below are repository-relative.

## Existing path

| File | Observation / required treatment |
| --- | --- |
| `capacitor.config.ts` | `appId=com.r001.anip`, `appName=multiverse_nx_work`, `webDir=dist/apps/r001/.output/public`; all are target-specific defaults, not r017/r033 readiness. No `server.url` configured. |
| `package.json`, `.nvmrc` | Node `>=22.22.1 <23`, pin 22.22.2; pnpm 11.21.0. Capacitor core/android/CLI declared `^8.0.2`; inspect lock resolution. No dedicated APK script. |
| `apps/r017/project.json`, `apps/r033/project.json` | Build is `nuxi generate` then `inject-site-overlay-markers.mjs`; prepare generates runtime themes (r033 also runs Nuxt prepare). Outputs under `dist/apps/<tenant>/.output/public`. |
| Tenant `nuxt.config.ts` | `ssr:false`; build emits static SPA. r017 manually reads local env only outside production, but isolated builds must still control Nuxt dotenv inputs. |
| `docs/site-overlay.md`, `scripts/apply-site-overlay.mjs` | Real site runtime/head/theme/public overlay is applied after clean build. Legacy `/env.js` is no longer supported. An empty marker is not a configured app. |
| Tenant `src/plugins/runtime-env.client.ts` | Pre plugin applies `window.__ENV__`; r017 uses `retainPublicConfigAgentCode:false`. Build-time env alone is not a replacement for a verified overlay. |
| `android/app/build.gradle` | namespace/applicationId `com.r001.anip`, versionCode 1/versionName 1.0; release has no signingConfigs. |
| `android/app/src/main/res/values/strings.xml` | Default app/title/package/scheme values; inspect icons and splash in `res/` separately. |
| `android/app/src/main/java/com/okbet/anip/MainActivity.java` | Filesystem path says okbet, Java declaration says `com.r001.anip`; declaration and manifest resolution matter. Do not infer a package from folder spelling or call this mismatch alone a proved runtime bug. |
| `android/app/src/main/AndroidManifest.xml` | `.MainActivity`, FileProvider using `${applicationId}`, Internet/Camera/WRITE_EXTERNAL_STORAGE declarations. Inspect current permissions against actual required features and SDK; do not remove blindly. |
| `android/build.gradle`, wrapper | AGP 8.13.0; Gradle wrapper 8.14.3. |
| `android/variables.gradle` | minSdk24, compile/targetSdk36. Actual AGP8.13 trial requested build-tools35.0.0; installing build-tools36 alone was insufficient. |
| `android/app/capacitor.build.gradle`, installed capacitor Android build | Java source/target 21. Generated plugin dependencies include Camera, Filesystem, StatusBar. No inspected dedicated IAB/browser plugin equivalent to old FA11. |
| `android/capacitor.settings.gradle` | Generated pnpm-specific paths to Capacitor8.0.2 and plugins; regenerate via sync in the actual isolated workspace. |

The survey shell reported Node25.9.0 (outside the repo range) and `/usr/libexec/java_home -V` could not locate a registered JDK. This does not prove JDK21 is absent from every custom path or Android Studio bundle. Verify effective runtime/JAVA_HOME; no SDK or Gradle build readiness was established in this survey.

## Native integration gaps to resolve per target

- `libs/shared/ui-layer/src/lib/api/axiosInterceptors.ts` uses runtime `apiBase` and `Agentcode`, with `/api` as the initial base; localhost8898 is selected only for `config.usePlatform && import.meta.dev`, not as a generic missing-config fallback. A native delivery still requires an effective absolute API URL. Live native-origin authorization was not tested.
- `useGetImage.ts` / `resolveStaticResourceBase` use runtime static URL/proxy target. The native package has no web development proxy: inspect effective absolute image URLs under the actual native origin, including CDN, fonts and remote locale.
- `components/referral/ReferralQRCodeCard.vue`, `ReferralSummaryCards.vue`, `composables/useReferralRebateFlow.ts` and `useAgentCollaborationFlow.ts` build registration URLs from `window.location.origin`. In a bundled APK that can be localhost, not the shareable website.
- `composables/useDeposit/index.ts` builds the payment close URL as `${window.location.origin}/windowClose`; it also opens a writable blank window for provider HTML. Confirm the gateway's authoritative callback requirements and native return handling before claiming payments work.
- `useGame.ts`, `useOpenGame.ts`, `utils/openGame.ts`, `useCmsLiveChat.ts`, `utils/tawkLoader.ts` and deposit code call `window.open`. A desktop popup test does not prove native popup, custom-scheme, customer-service or HTML flow equivalence. Inspect and test the installed Capacitor WebView implementation; add native handling only for required flows and authorized scope.
- `usePwaInstall.ts` detects native Capacitor and reports install unavailable; preserve the existing native detection. Do not recreate an in-app PWA install prompt.

The subsequent user request selects r017 / FA1M / FA11 / Fanpesa with final FA11 parity; see `fa11-final-parity.md`. Other sites must resolve their own identity. The initial source survey itself is not native acceptance evidence.

## Official references

- [Capacitor build workflow](https://capacitorjs.com/docs/basics/workflow): build web assets, sync, then build native.
- [Capacitor config](https://capacitorjs.com/docs/config): `webDir`, hostname/scheme and live-reload `server.url`. The installed 8.0.2 declarations also mark server.url/cleartext as unsuitable for production. Do not replace the bundled app with a remote website URL to bypass native integration work.
- [Environment setup](https://capacitorjs.com/docs/getting-started/environment-setup): consult the matching major-version documentation alongside the pinned repo toolchain, rather than upgrading to latest while packaging.

Preserve old-app requirements when explicitly requested, but do not copy Cordova's Ionic WebView, `beforeload` handlers, Java hook or hash-router change as if they were Capacitor APIs. Verify the current native engine and the requested observable behavior first.
