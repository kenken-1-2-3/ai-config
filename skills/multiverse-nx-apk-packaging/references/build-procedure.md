# NX APK procedure

Commands below describe the inspected workflow. The [FA11 r017 trial](fa11-r017-trial.md) later completed a signed native build; its integration and device limitations still apply. Run only inside the established isolated packaging root with explicit target inputs. Read the current scripts before invocation; do not use missing values as empty defaults.

## Inputs and staging

Record: `TENANT`, environment, parent/agent, config directory, public website URL, Android identity/display name/version, icon/splash paths, authorized signing reference and output location. Keep the real key and secret outside assets and source. APK direct-download and AAB store-delivery are different artifacts; do not swap them without a requirement.

For source dependencies use the pinned Node22.22.2/pnpm11.21.0 and frozen lockfile. If an isolated checkout's symlinked node_modules triggers `ERR_PNPM_UNSAFE_MODULES_DIR`, do not replace the main checkout's dependencies; use a supported isolated installation, or an already-installed compatible binary for read-only validation. Native sync/build must have correct dependency paths within its real workspace. If using a verified read-only dependency symlink for the isolated trial, redirect non-app Android subproject build directories under the isolated Android root before compiling; otherwise Gradle writes generated files into shared node_modules. Preserve the app output path and verify actual effective build directories.

Select JDK21 compatible with the inspected native source, use the repository Gradle wrapper, and install SDK platform36 plus the build-tools version actually requested by AGP. In the 2026-10-12 r017 trial, AGP8.13 required `build-tools;35.0.0` for `:capacitor-camera:compileReleaseJavaWithJavac` even though compile/targetSdk is36 and build-tools36 was installed. Do not infer buildToolsVersion from compileSdk. Use the existing authorization for the applicable SDK license and verify the license accepted by Gradle. Actual `com.android.tools:repository:31.13.0` hashes the raw official license UTF-8 text; trimming the text before SHA1 produced an unrecognized hash in this trial. Prefer the supported SDK license tooling, or match its exact hashing behavior after inspecting the installed library; never fabricate acceptance or infer it from a directory existing. A fresh task `GRADLE_USER_HOME` may isolate cache failures without deleting shared caches. Do not run the old Cordova SDK/tool installation script here.

## Web build and site overlay

From the isolated root after selecting `TENANT` and verifying its project:

```sh
pnpm exec nx show project "$TENANT" --json
NODE_ENV=production pnpm exec nx build "$TENANT" --skip-nx-cache
```

Use a fresh output and controlled build environment. In the inspected source, r017's cache inputs list only agentCode explicitly, while r033 lists more environment fields; do not risk a previous site's cached output. Review `.env` inputs without printing secrets, and ensure dev fixtures/mock modes are not enabled.

Copy `dist/apps/$TENANT/.output/public` to a task-owned site staging directory and point isolated `capacitor.config.ts` `webDir` at that exact directory. Supply its absolute path as `APK_WEB_DIR` below; supply the authoritative site config directory as `SITE_CONFIG_DIR`:

```sh
node scripts/apply-site-overlay.mjs \
  --public-dir "$APK_WEB_DIR" \
  --config-dir "$SITE_CONFIG_DIR"
```

Resolve the config using frontend-config's current environment/parent/project/agent mapping (`docs/site-overlay.md`), not a guessed folder or copied FA11 config. If an authoritative layout snapshot governs this site, include `--site-layout-file` according to the script contract; do not pass both snapshot and runtime colors. Confirm tenant/theme/agent alignment.

The current overlay can download site SEO from S3 through AWS CLI. Permission failure is a concrete missing input; do not label the overlay complete or silently strip required head blocks. Keep remote reads separate from publishing. Build-specific native exclusions require an actual requirement and evidence, not automatic removal of PWA/head content.

Inspect staged HTML `window.__ENV__`, theme files and copied public content before sync. Required API/CDN URLs must resolve for the native origin; no live-reload/dev proxy/localhost8898 fallback. `index.html` must exist and all referenced `_nuxt` chunks must be present. Each agent uses a new clean staging copy.

## Android identity and resources

Before sync, update only the isolated target package's authoritative native source:

- Capacitor appId/appName/webDir.
- Gradle applicationId/namespace, versionName and increasing versionCode.
- Java package/launch activity alignment; manifest references; strings for label and custom URL scheme where required.
- Supplied icons and splash resources; the manifest uses mipmap icons, so changing the web favicon alone does not update the launcher.
- Requested native configuration/plugins only. Preserve lockfiles and native source changes needed for reproducibility; do not copy old Cordova options into Capacitor.

The repo already declares `@capacitor/assets`; inspect the installed CLI and source asset naming before using it. Verify all resulting Android density/adaptive icons and splash behavior. Do not invent missing branding.

From the isolated root:

```sh
pnpm exec cap sync android
```

Verify `android/app/src/main/assets/public` equals the intended staged web assets and inspect generated `capacitor.config.json` and plugin registration. Reject stale r001 assets, another site's runtime identity, live-reload server.url and unrequested cleartext. Repeat web build/overlay/sync after any web input changes; repeat sync after relevant config/plugin changes.

## Build, signing and verification

From isolated `android/`, with verified JDK/SDK paths:

```sh
./gradlew --version
./gradlew :app:assembleRelease
```

The expected APK directory is `android/app/build/outputs/apk/release`; discover actual output and signing status. The inspected Gradle release block has no signing config. Either configure release signing with authorized protected inputs or align/sign the unsigned APK with SDK tools. Never distribute a debug key as a production update. For an explicitly requested AAB, use the corresponding bundle task and its signing workflow, not APK signing commands.

Verify the signed delivery copy:

```sh
apksigner verify --verbose --print-certs "$APK_FILE"
aapt dump badging "$APK_FILE"
shasum -a 256 "$APK_FILE"
```

Run SDK-appropriate zipalign checks, including current page-alignment requirements if the APK contains native `.so` libraries; do not inherit the old Cordova 4-byte check as a blanket result. Check ZIP integrity, effective package/versions, assets, icons, plugins, unintended source maps/private data, and certificate continuity against the intended previous app.

Use desktop port9000/Chrome only for web checks. The user owns APK installation; do not run device/test-helper installation or require phone access during packaging. Only when separately requested, inspect installation, cold startup/logcat, WebView network traffic and required native flows on the specified device/emulator. Preserve user data; do not uninstall to hide a certificate mismatch. Native-origin API and payment callback gaps must remain explicitly blocked until resolved and tested.

Retain a verification record and any scoped native/web patch with the artifact. Do not claim an actual build/device pass from this procedure, static inspection, mocked network results or a desktop browser test.
